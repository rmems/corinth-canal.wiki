<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Overview

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [Cargo.toml](https://github.com/rmems/corinth-canal/blob/main/Cargo.toml)
- [README.md](https://github.com/rmems/corinth-canal/blob/main/README.md)
- [docs/ARCHITECTURE.md](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md)
- [docs/RUN_PROFILES.md](https://github.com/rmems/corinth-canal/blob/main/docs/RUN_PROFILES.md)

</details>



`corinth-canal` is the single-crate reference implementation of the `rmems` SNN-logic quantization bridge. It serves as the primary research environment for mapping high-frequency hardware telemetry to Mixture-of-Experts (MoE) routing decisions through a Spiking Neural Network (SNN) pipeline [README.md:1-12](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:1-7](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md).

The project integrates telemetry encoding, a Generalized Integrate-and-Fire (GIF) hidden layer, spike-to-embedding projection, and a GGUF-backed routing bridge into a unified validation loop known as the SAAQ (Signal-to-Artifact Alignment Quantization) research path [README.md:10-14](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:29-30](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md).

### The End-to-End Pipeline

The system transforms raw hardware metrics into expert selection weights through a multi-stage pipeline that supports both CPU and GPU execution paths [README.md:16-37](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:32-33](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md). The pipeline is designed to be deterministic, allowing for research replay of recorded telemetry via tools like `csv_replay.rs` [README.md:128-129](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/RUN_PROFILES.md:160-164](https://github.com/rmems/corinth-canal/blob/main/docs/RUN_PROFILES.md).

#### Pipeline Flow: Natural Language to Code Entities
The following diagram maps the conceptual pipeline stages to their respective implementation entities in the codebase.

**Diagram: Pipeline Logical Mapping**
```mermaid
graph TD
    subgraph "Input_Space"
        A["Hardware Telemetry"] --> B["TelemetrySnapshot"]
    end

    subgraph "SNN_Core"
        B --> C1["TelemetryEncoder (CPU)"]
        B --> C2["project_snapshot_current (GPU)"]
        C1 --> D["Ternary Events (+1, 0, -1)"]
        C2 --> D
        D --> E1["SignedSplitBankBridge (CPU)"]
        D --> E2["GPU input_spikes (GPU)"]
        E1 --> F1["SparseGifHiddenLayer (CPU)"]
        E2 --> F2["gif_step_weighted_tick (GPU)"]
        F1 --> G["Hidden Spike Train"]
        F2 --> G
    end

    subgraph "MoE_Integration"
        G --> H["Projector"]
        H --> I["Router"]
        I --> J["Expert Selection / Weights"]
    end

    subgraph "Research_Output"
        J --> K["SnnDualLatentCalibrator"]
        K --> L["latent_telemetry.csv"]
    end

    style B fill:none,stroke-dasharray: 5 5
    style I fill:none,stroke-dasharray: 5 5
```
**Sources:** [README.md:16-37](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:9-30](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md), [docs/RUN_PROFILES.md:46-52](https://github.com/rmems/corinth-canal/blob/main/docs/RUN_PROFILES.md)

### Key Concepts

*   **Telemetry Snapshot:** A data structure carrying `gpu_temp_c`, `gpu_power_w`, `cpu_tctl_c`, `cpu_package_power_w`, and `timestamp_ms` [README.md:98-105](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/RUN_PROFILES.md:168-170](https://github.com/rmems/corinth-canal/blob/main/docs/RUN_PROFILES.md).
*   **GIF Hidden Layer:** A funnel layer implementing the Generalized Integrate-and-Fire model with adaptive thresholds [docs/ARCHITECTURE.md:42-43](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md).
*   **Projector:** Converts sparse spiking activity into a dense 2048-dimensional embedding (`EMBEDDING_DIM`) using modes like `RateSum`, `TemporalHistogram`, `MembraneSnapshot`, or `SpikingTernary` [README.md:83-89](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:23-24](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md).
*   **Router:** A GGUF-backed bridge that parses model checkpoints, resolves `ModelFamily` (e.g., `Olmoe`, `Qwen3Moe`, `DeepSeek2`, `Gemma4`, `LlamaMoe`, `Zaya`, `Glm4`), and selects experts based on the projected SNN embedding [README.md:52-72](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:122-146](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md).
*   **SAAQ Calibration:** The Signal-to-Artifact Alignment Quantization loop that evaluates latent trajectories using rules like `SaaqV1_5SqrtRate` or `LegacyV1_0` and emits telemetry for research analysis [README.md:106-110](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/RUN_PROFILES.md:46-52](https://github.com/rmems/corinth-canal/blob/main/docs/RUN_PROFILES.md).

### System Architecture

The codebase maintains a strict separation between host orchestration logic and accelerated GPU kernels. GPU acceleration is managed by the `GpuAccelerator` facade and specialized CUDA kernels targeting the `sm_120` architecture [README.md:180-182](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:48-67](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md), [Cargo.toml:37-44](https://github.com/rmems/corinth-canal/blob/main/Cargo.toml).

**Diagram: System Component Interaction**
```mermaid
graph LR
    subgraph "Host_Rust_Orchestration"
        CORE["src/model/core.rs"]
        TEMPORAL["src/model/temporal.rs"]
        MOE["src/moe/mod.rs"]
        LATENT["src/latent.rs"]
    end

    subgraph "Accelerator_Layer"
        ACCEL["src/gpu/mod.rs"]
        KERNELS["spiking_network.cu"]
        SHIM["myelin_shim.cu"]
    end

    subgraph "Storage_and_IO"
        GGUF[".gguf Checkpoint"]
        CSV_IN["telemetry.csv"]
        CSV_OUT["latent_telemetry.csv"]
    end

    CSV_IN --> CORE
    GGUF --> MOE
    CORE --> TEMPORAL
    TEMPORAL --> ACCEL
    ACCEL --> KERNELS
    ACCEL --> SHIM
    TEMPORAL --> LATENT
    LATENT --> CSV_OUT
```
**Sources:** [docs/ARCHITECTURE.md:103-120](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md), [README.md:48-62](https://github.com/rmems/corinth-canal/blob/main/README.md), [Cargo.toml:37-44](https://github.com/rmems/corinth-canal/blob/main/Cargo.toml)

### Child Pages

Detailed documentation on specific subsystems is organized into the following child pages:

*   **[Getting Started](1.1-Getting-Started)**: Setup instructions, environment configuration via `.env.local`, the `justfile` recipe catalogue, feature flags (`cuda`, `gpu-stub`, `gguf`, `ci`), and how to run the primary research loop and smoke tests.
*   **[Pipeline Architecture](1.2-Pipeline-Architecture)**: Detailed walkthrough of the full data pipeline: `TelemetrySnapshot` → `TelemetryEncoder` → ternary events → `SignedSplitBankBridge` → `SparseGifHiddenLayer` → `Projector` → `Router` → SAAQ calibration. Covers both CPU and GPU execution paths and the module map.

### Project Governance and Promotion

`corinth-canal` follows a "promotion ladder" where components graduate from this reference repository into modular `rmems-*` crates (e.g., `rmems-model`, `rmems-moe`, `rmems-gpu`) as they reach maturity levels: `reference` → `stabilizing` → `proven` → `frozen` [README.md:41-44](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:3-7](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md).

For the current status of specific modules, see `docs/MODULE_STATUS.md` and the machine-readable `manifests/proven_components.toml` [README.md:120-122](https://github.com/rmems/corinth-canal/blob/main/README.md).

**Sources:** [README.md:39-44](https://github.com/rmems/corinth-canal/blob/main/README.md), [README.md:112-122](https://github.com/rmems/corinth-canal/blob/main/README.md), [docs/ARCHITECTURE.md:1-7](https://github.com/rmems/corinth-canal/blob/main/docs/ARCHITECTURE.md)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `cb57fce` (main @ 0.1.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
