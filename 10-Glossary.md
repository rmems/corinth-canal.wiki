<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# Glossary

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](https://github.com/rmems/corinth-canal/blob/main/README.md)
- [docs/SAAQ_FORMULA_COMPARISON.md](https://github.com/rmems/corinth-canal/blob/main/docs/SAAQ_FORMULA_COMPARISON.md)
- [src/latent.rs](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
- [src/lib.rs](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)
- [src/model/temporal.rs](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)
- [src/moe/mod.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)
- [src/types.rs](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

</details>



This page provides definitions for codebase-specific terms, abbreviations, and domain concepts used in `corinth-canal`. It maps natural language concepts to their specific implementations and data structures.

## 1. Core System Concepts

| Term | Definition | Code Pointer |
| :--- | :--- | :--- |
| **TelemetrySnapshot** | The primary input struct containing hardware metrics (temperature, power, timestamp). | [src/types.rs:69-75](https://github.com/rmems/corinth-canal/blob/main/src/types.rs) |
| **Funnel** | The Spiking Neural Network (SNN) hidden layer that processes telemetry into sparse spikes. | [src/lib.rs:80-83](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs) |
| **Projector** | A module that transforms sparse spike activity into a dense embedding vector. | [src/lib.rs:75-75](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs) |
| **Router** | The GGUF/Safetensors bridge that selects experts and weights based on the projector's output. | [src/moe/mod.rs:106-119](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs) |
| **SAAQ** | Spiking Adaptive Activity Quantization — corinth-canal's own quantization research loop (a separate program from Spikenaut-SNN). | [src/latent.rs:12-17](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs) |

**Sources:** [src/types.rs:69-75](https://github.com/rmems/corinth-canal/blob/main/src/types.rs), [src/lib.rs:80-83](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs), [src/moe/mod.rs:106-119](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/latent.rs:12-17](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

---

## 2. Spiking Neural Network (SNN) Terms

### 2.1 Telemetry and Encoding
*   **Ternary Events**: Telemetry values encoded into `+1`, `0`, or `-1` representing directional change. [src/lib.rs:16-17](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)
*   **SignedSplitBankBridge**: A bridge that expands ternary events into a binary spike train suitable for the SNN. [src/lib.rs:81-81](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)
*   **FUNNEL_INPUT_NEURONS**: Constant defining the input dimension (8 neurons) of the SNN. [src/lib.rs:81-81](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)
*   **FUNNEL_HIDDEN_NEURONS**: Constant defining the hidden layer size (128 neurons). [src/lib.rs:81-81](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)

### 2.2 Neuron Dynamics
*   **GIF (Generalized Integrate-and-Fire)**: The specific neuron model used in the hidden layer, characterized by membrane potential and adaptation. [src/model/temporal.rs:13-15](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)
*   **Membrane Potential**: The internal state of a neuron. If it exceeds a threshold, the neuron spikes. [src/moe/mod.rs:114-115](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)
*   **Adaptation**: A mechanism where a neuron's threshold increases after spiking to prevent over-activity. [src/model/temporal.rs:92-93](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)

### 2.3 Projection Modes
The `ProjectionMode` determines how `FunnelActivity` is flattened into a `EMBEDDING_DIM` (2048) vector:
*   **RateSum**: Sum of spikes over the temporal window. [src/types.rs:141-141](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **TemporalHistogram**: Distribution of spikes over time bins. [src/types.rs:142-142](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **MembraneSnapshot**: Final state of neuron membrane potentials. [src/types.rs:143-143](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **SpikingTernary**: A learned projection of binary spikes into a ternary space. [src/types.rs:145-145](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

**Data Flow: Telemetry to Embedding**
```mermaid
graph TD
    A["TelemetrySnapshot (f32)"] -- "TelemetryEncoder" --> B["Ternary Events (+1/0/-1)"]
    B -- "SignedSplitBankBridge" --> C["Input Spike Train"]
    C -- "SparseGifHiddenLayer" --> D["Hidden Spikes & Membrane"]
    D -- "Projector (ProjectionMode)" --> E["EMBEDDING_DIM (2048)"]

    subgraph "Code Entities"
    direction LR
    E_struct["src/types.rs: EMBEDDING_DIM"]
    Encoder_fn["src/telemetry.rs: TelemetryEncoder"]
    Temporal_fn["src/model/temporal.rs: tick_gpu_temporal"]
    end
```
**Sources:** [src/lib.rs:16-32](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs), [src/types.rs:140-146](https://github.com/rmems/corinth-canal/blob/main/src/types.rs), [src/model/temporal.rs:13-44](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs), [src/types.rs:9-9](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

---

## 3. Mixture-of-Experts (MoE) Routing

### 3.1 Checkpoint Handling
*   **GGUF**: The primary file format for MoE checkpoints, parsed in-repo. [src/moe/mod.rs:102-102](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)
*   **Safetensors**: Alternative checkpoint format supported for header inspection and manifests. [src/moe/mod.rs:103-103](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)
*   **MappedGgufCheckpoint**: A memory-mapped GGUF file allowing direct access to tensors. [src/moe/mod.rs:19-20](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)
*   **ModelFamily**: Enumeration of supported MoE architectures (e.g., `Olmoe`, `DeepSeek2`, `Qwen3Moe`, `Gemma4`, `LlamaMoe`, `Zaya`, `Glm4`). [src/types.rs:13-37](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **SynapseSource**: The origin of weights used for routing, ranging from `RoutingF32` to `SyntheticFallback`. [src/moe/mod.rs:76-77](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)
*   **GGML_TYPE**: Quantization format identifiers used in GGUF files (e.g., `GGML_TYPE_Q8_0`, `GGML_TYPE_Q5_K`, `GGML_TYPE_F16`). [src/moe/mod.rs:23-26](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)

### 3.2 Routing Modes
*   **StubUniform**: Returns fixed, uniform expert weights (used for testing). [src/types.rs:151-151](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **DenseSim**: Simulates routing using dense matrix multiplication. [src/types.rs:152-152](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **SpikingSim**: The production mode using SNN-driven selection logic. [src/types.rs:154-154](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

**Bridge: Model Logic to GGUF Tensors**
```mermaid
graph LR
    Router["Router (src/moe/mod.rs)"] --> Adapter["ModelAdapter (src/moe/adapter.rs)"]
    Adapter --> MappedGguf["MappedGgufCheckpoint (src/moe/gguf/mod.rs)"]
    Router --> CheckpointBackend["CheckpointBackend (src/moe/mod.rs)"]
    
    subgraph "Synapse Weight Loading"
    temporal["src/model/temporal.rs: ensure_temporal_synapse_weights"] --> reg["load_synapse_weights_f16_registered"]
    temporal --> dequant["load_dequant_synapse"]
    end
```
**Sources:** [src/moe/mod.rs:106-119](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/types.rs:150-155](https://github.com/rmems/corinth-canal/blob/main/src/types.rs), [src/moe/mod.rs:23-26](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/model/temporal.rs:99-182](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)

---

## 4. SAAQ Calibration Terms

*   **SnnLatentSnapshot**: A record of the SNN's latent state at a specific tick, including entropy and firing rates. [src/latent.rs:20-43](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
*   **SnnDualLatentCalibrator**: A component that calculates two SAAQ rules simultaneously for comparison. [src/latent.rs:186-194](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
*   **avg_pop_firing_rate_hz**: Average population firing rate across the hidden layer. [src/latent.rs:82-83](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
*   **routing_entropy**: The normalized entropy of the expert weights, measuring selection diversity. [src/latent.rs:92-92](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

### SAAQ Update Rules
1.  **LegacyV1_0**: Uses a linear combination of firing rate, membrane pressure, and entropy. [src/latent.rs:96-104](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
2.  **SaaqV1_5SqrtRate**: A simplified rule using the square root of the firing rate. [src/latent.rs:105-107](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

**Sources:** [src/latent.rs:12-17](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:20-43](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:95-108](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [docs/SAAQ_FORMULA_COMPARISON.md:16-51](https://github.com/rmems/corinth-canal/blob/main/docs/SAAQ_FORMULA_COMPARISON.md)

---

## 5. GPU Acceleration Layer

*   **gif_step_weighted_tick**: The primary Rust method for advancing the SNN state on the GPU. [src/model/temporal.rs:62-62](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)
*   **project_snapshot_current**: Encodes telemetry snapshots directly into the GPU input buffer. [src/model/temporal.rs:56-56](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)
*   **load_synapse_weights_f16_registered**: Direct-load path for F16 weights into GPU memory. [src/model/temporal.rs:116-116](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)
*   **prepare_gpu_temporal**: Initializes the GPU state for a stateful temporal loop. [src/model/temporal.rs:18-23](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs)
*   **snn_gpu_routing_telemetry.csv**: CSV artifact containing per-token routing performance metrics. [src/types.rs:112-116](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

**Sources:** [src/model/temporal.rs:1-182](https://github.com/rmems/corinth-canal/blob/main/src/model/temporal.rs), [src/types.rs:112-118](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

---

## 6. Observability and Infrastructure

*   **HybridError**: Unified error type for the framework covering config, loading, and I/O. [src/error.rs:12-44](https://github.com/rmems/corinth-canal/blob/main/src/error.rs)
*   **CloudModelSpec**: Metadata for models executed via cloud providers like Dioscuri-Cloud. [src/types.rs:193-219](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)
*   **justfile**: A command runner containing recipes for building and testing. [README.md:158-160](https://github.com/rmems/corinth-canal/blob/main/README.md)
*   **ShipOfTheseus**: The name of the primary self-hosted GPU runner (RTX 5080). [README.md:182-183](https://github.com/rmems/corinth-canal/blob/main/README.md)
*   **SnnLatentCsvExporter**: Helper to write latent snapshots to a CSV file for research analysis. [src/latent.rs:144-156](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

**Sources:** [src/error.rs:12-44](https://github.com/rmems/corinth-canal/blob/main/src/error.rs), [src/types.rs:193-219](https://github.com/rmems/corinth-canal/blob/main/src/types.rs), [src/latent.rs:144-156](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
