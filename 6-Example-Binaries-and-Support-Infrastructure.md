<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# Example Binaries and Support Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/csv_replay.rs](https://github.com/rmems/corinth-canal/blob/main/examples/csv_replay.rs)
- [examples/gpu_smoke_test.rs](https://github.com/rmems/corinth-canal/blob/main/examples/gpu_smoke_test.rs)
- [examples/support/mod.rs](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs)
- [examples/synapse_diagnostic.rs](https://github.com/rmems/corinth-canal/blob/main/examples/synapse_diagnostic.rs)

</details>



This section provides an overview of the example entry points and the shared infrastructure that supports research, validation, and diagnostic tasks within the `corinth-canal` repository. The codebase separates high-performance runtime logic (in `src/`) from the orchestration and observability logic used for experiments (in `examples/support/`).

## Support Library

The support library provides the shared plumbing required to run reproducible SAAQ (Spiking Adaptive Activity Quantization) experiments. It manages the transition from environment variables to concrete code entities, handling model discovery, telemetry resolution, and embedding generation.

*   **Model Discovery:** Uses `ValidationModelSpec` to track model metadata, including the slug, family, and optional routing mode overrides [examples/support/mod.rs:35-43](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs). It resolves models via precedence levels: explicit `LINEUP_CONFIG` files, the `CHECKPOINT_PATH` environment variable, or local autodiscovery [examples/support/config.rs:84-90](https://github.com/rmems/corinth-canal/blob/main/examples/support/config.rs).
*   **Telemetry Resolution:** The `ResolvedTelemetry` struct and `resolve_telemetry_source` function determine whether to use synthetic sinusoids or real-world data from CSV files [examples/support/config.rs:54-54](https://github.com/rmems/corinth-canal/blob/main/examples/support/config.rs), [examples/support/mod.rs:27-27](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs).
*   **Embedding Pipeline:** Supports multiple backends via `PromptEmbeddingProvider` (Ollama or a deterministic `SyntheticFallback`) to convert text prompts into high-dimensional vectors [examples/support/mod.rs:157-161](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs), [examples/support/mod.rs:175-182](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs).
*   **Configuration:** The `RunConfig` struct acts as a single source of truth, aggregating all `.env.local` settings into a typed object for example binaries [examples/support/config.rs:49-68](https://github.com/rmems/corinth-canal/blob/main/examples/support/config.rs).

For details, see [Support Library](6.1-Support-Library).

### Infrastructure Component Mapping
The following diagram illustrates how environment-level configurations map to internal support structures.

**Support Logic Flow**
```mermaid
graph TD
    N00eec6[".env.local / Environment Variables"] -- "RunConfig::from_env" --> CFG["RunConfig (Struct)"]
    CFG -- "Precedence Logic" --> DISCO["resolve_validation_models()"]
    DISCO -- "Loads" --> VMS["ValidationModelSpec"]
    CFG -- "Source Selection" --> TEL["resolve_telemetry_source()"]
    TEL -- "CSV/Synthetic" --> RTEL["ResolvedTelemetry"]
    CFG -- "Backend Choice" --> EMB["prompt_embedding_for_validation()"]
    EMB -- "Ollama/Hash" --> VEC["Vec<f32> Embedding"]

    subgraph "examples/support/mod.rs"
        VMS["ValidationModelSpec"]
        RTEL["ResolvedTelemetry"]
    end
```
Sources: [examples/support/config.rs:75-105](https://github.com/rmems/corinth-canal/blob/main/examples/support/config.rs), [examples/support/mod.rs:35-43](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs), [examples/support/mod.rs:175-182](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs)

---

## Observability Infrastructure

The observability layer ensures that every experimental run is traceable and diagnostic data is preserved even in the event of failures. It integrates OpenTelemetry for distributed tracing and Sentry for error tracking.

*   **Lifecycle Management:** The `CommandObserver` tracks a run from `start_command` to `finish`, automatically calculating duration and attaching system metadata like Git SHAs [examples/support/observability.rs:71-78](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs).
*   **Diagnostic Data:** Uses `SafeDiagnosticData` and `OwnedDiagnosticData` to store model slugs, SAAQ rules, and validation statuses [examples/support/observability.rs:30-37](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs), [examples/support/observability.rs:88-95](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs).
*   **Telemetry Export:** Integrates with New Relic via an OTLP/HTTP exporter. It maps internal spans to the `SdkTracerProvider` to provide visibility into performance [examples/support/observability.rs:159-210](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs).
*   **Error Classification:** Standardizes `validation_status` and `error_category` strings to allow for structured querying of experiment failures [examples/support/observability.rs:119-123](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs).

For details, see [Observability Infrastructure](6.2-Observability-Infrastructure).

### Observability Entity Relationship
This diagram shows the relationship between the observer lifecycle and external telemetry sinks.

**Observability Mapping**
```mermaid
graph LR
    CO["CommandObserver"] -- "Wraps" --> ODD["OwnedDiagnosticData"]
    CO -- "Updates" --> SPAN["opentelemetry_sdk::trace::Span"]
    ODD -- "Export" --> NR["New Relic (OTLP/HTTP)"]
    CO -- "Capture" --> SEN["Sentry SDK"]
    
    subgraph "examples/support/observability.rs"
        CO["CommandObserver"]
        ODD["OwnedDiagnosticData"]
        SD["SafeDiagnosticData"]
    end
    
    SD -.->|"Merge"| ODD
```
Sources: [examples/support/observability.rs:71-78](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs), [examples/support/observability.rs:97-117](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs), [examples/support/observability.rs:159-165](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs)

---

## Example Binaries Reference

The repository includes a variety of specialized binaries for testing different layers of the stack, from low-level CUDA kernels to high-level SAAQ calibration loops.

| Binary | Purpose | Key Code Entities |
| :--- | :--- | :--- |
| `gpu_smoke_test` | Validates GPU temporal simulation and kernel execution [examples/gpu_smoke_test.rs:79-100](https://github.com/rmems/corinth-canal/blob/main/examples/gpu_smoke_test.rs). | `GpuAccelerator`, `tick_gpu_temporal` |
| `csv_replay` | Replays deterministic telemetry for SNN debugging [examples/csv_replay.rs:154-165](https://github.com/rmems/corinth-canal/blob/main/examples/csv_replay.rs). | `TelemetryFunnel`, `Model::forward_activity` |
| `synapse_diagnostic` | Inspects dequantized weights and synapse tensors [examples/synapse_diagnostic.rs:47-66](https://github.com/rmems/corinth-canal/blob/main/examples/synapse_diagnostic.rs). | `Router::load_with_family_and_mode`, `GpuSynapseTensorDescriptor` |
| `telemetry_bridge` | Demonstrates routing logic with mock telemetry [examples/telemetry_bridge.rs:45-55](https://github.com/rmems/corinth-canal/blob/main/examples/telemetry_bridge.rs). | `Router`, `RoutingMode` |
| `safetensors_manifest` | Generates JSON manifests for Safetensors checkpoints. | `MappedSafetensorsCheckpoint` |
| `saaq_latent_calibration` | Main research loop for SAAQ formula validation. | `SnnLatentCalibrator`, `SaaqUpdateRule` |
| `validate_matrix` | Runs a sweep across multiple models and telemetry sources. | `RunConfig`, `ValidationModelSpec` |

### Example Execution Logic
This diagram demonstrates how an example binary (using `gpu_smoke_test` as a template) interacts with the support library and the core `Model` to perform validation.

**Example Binary Workflow**
```mermaid
graph TD
    START["main()"] -- "Load Env" --> ENV[".env.local"]
    START -- "Init" --> SEN["observability::init_sentry"]
    START -- "Run" --> RUN["run(observer)"]
    RUN -- "Config" --> RCFG["RunConfig::from_env()"]
    RUN -- "Setup" --> ACC["GpuAccelerator::new()"]
    RUN -- "Init Model" --> MOD["Model::new()"]
    RUN -- "Prepare" --> PREP["model.prepare_gpu_temporal()"]
    RUN -- "Loop" --> TICK["model.tick_gpu_temporal()"]
    TICK -- "Result" --> VAL["validate_gpu_tick_state()"]
    RUN -- "Finish" --> FIN["observer.finish()"]

    subgraph "examples/gpu_smoke_test.rs"
        RUN
        VAL
    end
```

For details, see [Example Binaries Reference](6.3-Example-Binaries-Reference).

Sources: [examples/support/mod.rs:35-43](https://github.com/rmems/corinth-canal/blob/main/examples/support/mod.rs), [examples/support/config.rs:49-68](https://github.com/rmems/corinth-canal/blob/main/examples/support/config.rs), [examples/support/observability.rs:71-78](https://github.com/rmems/corinth-canal/blob/main/examples/support/observability.rs), [examples/gpu_smoke_test.rs:11-38](https://github.com/rmems/corinth-canal/blob/main/examples/gpu_smoke_test.rs), [examples/csv_replay.rs:46-62](https://github.com/rmems/corinth-canal/blob/main/examples/csv_replay.rs), [examples/synapse_diagnostic.rs:153-160](https://github.com/rmems/corinth-canal/blob/main/examples/synapse_diagnostic.rs)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
