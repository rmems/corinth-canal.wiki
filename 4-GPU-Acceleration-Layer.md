<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# GPU Acceleration Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/gpu/wrappers/accelerator.rs](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs)
- [src/gpu/wrappers/kernel.rs](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs)
- [src/gpu/wrappers/sentry_capture.rs](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs)

</details>



The GPU Acceleration Layer provides the high-performance CUDA-backed execution path for the `corinth-canal` SNN simulation. It manages the lifecycle of GPU resources, from CUDA context initialization and memory management to the execution of optimized neuro-spike kernels. This layer is specifically optimized for the `sm_120` (Blackwell / RTX 5080) architecture but maintains compatibility through PTX JIT fallbacks and a robust "stub" mode for CPU-only environments [src/gpu/wrappers/accelerator.rs:8-11](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs).

> **Build modes (since #218).** `--no-default-features` is the CPU-only build (no `gpu`/`model` modules). The default `cuda` feature compiles `src/gpu/kernels/*.cu` to `sm_120` fatbins plus the `myelin_shim` object and fails if `nvcc` is missing. `gpu-stub` (implies `cuda`) always takes the stub path (empty fatbins and a failing shim, even when `nvcc` is installed), so the API type-checks but `GpuAccelerator::is_ready()` is false. It is neither CUDA parity nor a no-CUDA build (`cust_raw` still requires a CUDA library layout); `tests/feature_contract.rs` pins the contract.

### System Overview: Natural Language to Code Entity Space

The following diagram illustrates how high-level GPU concepts map to specific entities within the codebase.

**GPU System Mapping**
```mermaid
graph TD
    subgraph "Natural-Language-Space"
        A["Accelerator-Facade"]
        B["CUDA-Context"]
        C["Kernel-Modules"]
        D["Device-Memory"]
        E["Error-Reporting"]
        F["C-ABI-Shim"]
    end

    subgraph "Code-Entity-Space"
        A1["GpuAccelerator"]
        B1["GpuContext"]
        C1["KernelModule"]
        D1["GpuBuffer"]
        E1["capture_launch_failure"]
        F1["ffi.rs"]
    end

    A --- A1
    B --- B1
    C --- C1
    D --- D1
    E --- E1
    F --- F1

    A1 -->|owns| B1
    A1 -->|owns| C1
    A1 -->|manages| D1
    C1 -->|loads| FATBIN["spiking_network_sm_120.fatbin"]
    A1 -->|reports-via| E1
    A1 -->|calls-critical-via| F1
```
Sources: [src/gpu/wrappers/accelerator.rs:56-64](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs), [src/gpu/wrappers/kernel.rs:48-51](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs), [src/gpu/wrappers/sentry_capture.rs:86-90](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs), [src/gpu/wrappers/kernel.rs:36-37](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs)

---

### GpuAccelerator and Wrappers

The `GpuAccelerator` serves as the primary entry point for all GPU operations. It handles the initialization of the `GpuContext` and the loading of `KernelModule` instances. A key feature is its "stub" capability: if no CUDA device is detected or if module loading fails, the accelerator enters a state where it gracefully informs the caller to fall back to CPU execution rather than crashing [src/gpu/wrappers/accelerator.rs:88-114](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs).

Internal state is managed via `TemporalState`, which encapsulates `GpuBuffer` allocations for neuron properties such as membrane potential, adaptation values, and synaptic weights [src/gpu/wrappers/accelerator.rs:37-54](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs). The `KernelModule` loads pre-compiled fatbinaries (e.g., `spiking_network_sm_120.fatbin`, `vector_similarity_sm_120.fatbin`, and `satsolver_sm_120.fatbin`) embedded at compile-time via `include_bytes!` [src/gpu/wrappers/kernel.rs:36-43](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs).

For details, see [GpuAccelerator and Wrappers](4.1-GpuAccelerator-and-Wrappers).

**GpuAccelerator Component Relationship**
```mermaid
graph LR
    ACC["GpuAccelerator"] -->|contains| CTX["GpuContext"]
    ACC -->|contains| MOD["KernelModule"]
    ACC -->|manages| STATE["TemporalState"]
    
    subgraph "TemporalState-Buffers"
        MEM["membrane:GpuBuffer_f32"]
        ADP["adaptation:GpuBuffer_f32"]
        WGT["weights_f32/weights_f16"]
        INC["input_current:GpuBuffer_f32"]
        SAAQ["saaq_partial_scores"]
        BEST["best_walker:GpuBuffer_u32"]
    end
    
    STATE --- MEM
    STATE --- ADP
    STATE --- WGT
    STATE --- INC
    STATE --- SAAQ
    STATE --- BEST
```
Sources: [src/gpu/wrappers/accelerator.rs:37-64](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs), [src/gpu/wrappers/kernel.rs:78-115](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs)

---

### CUDA Kernels

The core logic of the SNN resides in optimized CUDA kernels. These kernels are grouped into functional modules:

*   **Spiking Network:** Contains `lif_step`, `lif_step_weighted`, and `gif_step_weighted` (Generalized Integrate-and-Fire), as well as `project_snapshot_current` for telemetry encoding [src/gpu/wrappers/kernel.rs:81-94](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs).
*   **Vector Similarity:** Implements `cosine_similarity_batched` and `cosine_similarity_top_k` for routing operations [src/gpu/wrappers/kernel.rs:98-101](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs).
*   **SAT Solver:** Provides `satsolver_step` and reduction passes (`satsolver_best_reduce_pass1/2`) for SAAQ latent optimization [src/gpu/wrappers/kernel.rs:105-114](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs).
*   **Precision Handling:** Supports `SynapsePrecision::F32` and `SynapsePrecision::F16` [src/gpu/wrappers/accelerator.rs:31-35](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs). Critical F16 paths often launch through a C ABI shim to ensure Blackwell performance [src/gpu/wrappers/sentry_capture.rs:42-43](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs).

For details, see [CUDA Kernels](4.2-CUDA-Kernels).

Sources: [src/gpu/wrappers/kernel.rs:78-115](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs), [src/gpu/wrappers/accelerator.rs:31-35](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs)

---

### GPU Temporal Simulation

The simulation loop is orchestrated through high-level launchers in `GpuAccelerator`. The process involves uploading `TelemetrySnapshot` data, projecting it into input currents, and "ticking" the neural network state.

| Operation | Code Entity | Description |
| :--- | :--- | :--- |
| **Projection** | `project_snapshot_current` | Maps 4-channel telemetry to `N_NEURONS` current [src/gpu/wrappers/accelerator.rs:156-198](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs). |
| **LIF Tick** | `lif_step_tick` | Executes a standard Leaky Integrate-and-Fire update [src/gpu/wrappers/accelerator.rs:202-228](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs). |
| **GIF Tick** | `gif_step_weighted_tick` | Executes the full GIF loop including adaptation and synaptic weights [src/gpu/wrappers/accelerator.rs:230-258](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs). |
| **SAAQ Search** | `saaq_find_best_walker` | Finds the best latent walker for SAAQ calibration using on-device reduction [src/gpu/wrappers/accelerator.rs:260-318](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs). |

The simulation uses specific grid/block alignments (e.g., `TEMPORAL_BLOCK_SIZE = 256`, `TEMPORAL_GRID_SIZE = 8`) to match Blackwell architecture requirements [src/gpu/wrappers/accelerator.rs:25-27](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs).

For details, see [GPU Temporal Simulation](4.3-GPU-Temporal-Simulation).

Sources: [src/gpu/wrappers/accelerator.rs:23-54](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs), [src/gpu/wrappers/accelerator.rs:156-318](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs)

---

### Observability and Error Handling

The GPU layer integrates with Sentry to provide detailed diagnostics for kernel launch failures via `capture_launch_failure` [src/gpu/wrappers/sentry_capture.rs:86-90](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs). When a kernel fails, the system collects:
*   **LaunchContext:** Kernel name, launch type (PTX vs C ABI), and grid/block dimensions [src/gpu/wrappers/sentry_capture.rs:60-73](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs).
*   **JIT Logs:** If module loading fails, the system re-runs the load through the raw driver API to capture `CU_JIT_ERROR_LOG_BUFFER` and `CU_JIT_INFO_LOG_BUFFER` [src/gpu/wrappers/kernel.rs:15-19](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs).
*   **GPU Arch:** Automatically detects and tags the compute capability via `DeviceAttribute::ComputeCapabilityMajor/Minor` (e.g., `sm_120`) [src/gpu/wrappers/sentry_capture.rs:22-35](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs).

Sources: [src/gpu/wrappers/accelerator.rs:67-86](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/accelerator.rs), [src/gpu/wrappers/kernel.rs:158-170](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/kernel.rs), [src/gpu/wrappers/sentry_capture.rs:119-166](https://github.com/rmems/corinth-canal/blob/main/src/gpu/wrappers/sentry_capture.rs)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `ee6bddf` (main)*
