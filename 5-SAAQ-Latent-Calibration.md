<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# SAAQ Latent Calibration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [examples/saaq_latent_calibration.rs](https://github.com/rmems/corinth-canal/blob/main/examples/saaq_latent_calibration.rs)
- [src/latent.rs](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
- [src/lib.rs](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)

</details>



The **SAAQ (Spiking Adaptive Activity Quantization)** system represents the final stage of the `corinth-canal` research loop. It transforms high-dimensional SNN activity—such as firing rates, membrane potential dynamics, and routing entropy—into a scalar control signal (`saaq_delta_q_target`). This signal is intended to guide the quantization and compression of Mixture-of-Experts (MoE) weights in a closed-loop adaptive system [src/latent.rs:12-32](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs).

### Research Loop Overview

The SAAQ calibration process consumes outputs from the SNN funnel and the MoE router to compute latent metrics. These metrics are used to evaluate different "Update Rules" discovered via symbolic regression in the `Surrogate_Viz.jl` workbench.

```mermaid
graph TD
    subgraph "Natural_Language_Space"
        A["Hardware Metrics"]
        B["Spiking Activity"]
        C["Routing Decisions"]
    end

    subgraph "Code_Entity_Space"
        A --- D["TelemetrySnapshot"]
        B --- E["FunnelActivity"]
        C --- F["ModelOutput"]
        
        D & E & F --> G["SnnLatentCalibrator::observe()"]
        G --> H["SnnLatentSnapshot"]
        H --> I["SnnLatentCsvExporter::write_row()"]
    end

    subgraph "Artifact_Space"
        I --> J["latent_telemetry.csv"]
    end
```
**Sources:** [src/latent.rs:73-131](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:186-194](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/funnel.rs:81-83](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs), [src/types.rs:10-10](https://github.com/rmems/corinth-canal/blob/main/src/types.rs)

---

### Key Components

The calibration logic is encapsulated in several key entities that manage the transformation from spiking activity to structured telemetry.

| Entity | Role |
| :--- | :--- |
| `SnnLatentCalibrator` | The primary stateful observer that calculates firing rates and membrane derivatives over time [src/latent.rs:46-51](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). |
| `SnnDualLatentCalibrator` | A research-oriented wrapper that runs two different SAAQ rules in parallel for side-by-side comparison [src/latent.rs:186-200](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). |
| `SaaqUpdateRule` | An enum defining the mathematical formula used to calculate the delta-q target [src/latent.rs:13-17](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). |
| `SnnLatentSnapshot` | The data structure containing both raw hardware metrics and derived SNN latent features [src/latent.rs:20-43](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). |
| `SnnLatentCsvExporter` | A buffered writer that serializes snapshots into `latent_telemetry.csv` [src/latent.rs:144-146](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). |

**Sources:** [src/latent.rs:13-17](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:20-43](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:46-51](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:144-146](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:186-200](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

---

### Implementation and Formulae

The calibration logic bridges the gap between raw spiking events and the mathematical representations required by symbolic regression tools.

#### [5.1 SnnLatentCalibrator and Dual Calibrator](#)
The `SnnLatentCalibrator` implements `observe()`, which calculates the `avg_pop_firing_rate_hz` by normalizing spike counts against the window `dt` [src/latent.rs:73-83](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). It also tracks `membrane_dv_dt` (the rate of change in mean membrane potential) and `routing_entropy` derived from the router's `expert_weights` [src/latent.rs:85-92](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). The `SnnDualLatentCalibrator` is used to emit both `LegacyV1_0` and `SaaqV1_5SqrtRate` trajectories simultaneously, allowing researchers to compare rule performance without re-running experiments [src/latent.rs:186-200](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs).

For details, see [SnnLatentCalibrator and Dual Calibrator](5.1-SnnLatentCalibrator-and-Dual-Calibrator).

#### [5.2 SAAQ Formula Reference](#)
SAAQ utilizes two primary mathematical rules. **SAAQ 1.0 (LegacyV1_0)** is a complex linear blend of firing pressure, membrane pressure, and entropy [src/latent.rs:96-104](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). **SAAQ 1.5 (SaaqV1_5SqrtRate)** is a simplified AR(1) process driven by the square root of the firing rate, discovered via `SymbolicRegression.jl` [src/latent.rs:105-108](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs). The active rule is typically controlled via the `SAAQ_RULE` environment variable or configured during `SnnLatentCalibrator` initialization [src/latent.rs:58-63](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs).

For details, see [SAAQ Formula Reference](5.2-SAAQ-Formula-Reference).

#### [5.3 Validation Example and Artifacts](#)
The `saaq_latent_calibration.rs` example provides a complete execution lifecycle for the SAAQ system [examples/saaq_latent_calibration.rs:96-103](https://github.com/rmems/corinth-canal/blob/main/examples/saaq_latent_calibration.rs). It produces a structured directory of artifacts, including `latent_telemetry.csv` for fine-grained analysis and `summary.json` for high-level run metrics [examples/saaq_latent_calibration.rs:20-45](https://github.com/rmems/corinth-canal/blob/main/examples/saaq_latent_calibration.rs). These artifacts are compatible with the `Surrogate_Viz.jl` visualization suite for regression analysis.

For details, see [Validation Example and Artifacts](5.3-Validation-Example-and-Artifacts).

---

### Data Flow: Code to Telemetry

This diagram illustrates how code entities within `src/latent.rs` map to the resulting columns in the exported telemetry files.

```mermaid
classDiagram
    class SnnLatentSnapshot {
        +avg_pop_firing_rate_hz
        +membrane_dv_dt
        +routing_entropy
        +saaq_delta_q_target
        +saaq_delta_q_v15_target
    }
    class SnnLatentCsvExporter {
        +write_row(SnnLatentSnapshot)
    }
    class "latent_telemetry.csv" as LatentCSV {
        <<artifact>>
        column: "avg_pop_firing_rate_hz"
        column: "saaq_delta_q_target"
        column: "saaq_delta_q_v15_target"
        column: "routing_entropy"
    }

    SnnLatentSnapshot --> SnnLatentCsvExporter : "serialized_by"
    SnnLatentCsvExporter --> LatentCSV : "writes_to"
```
**Sources:** [src/latent.rs:20-43](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:149-156](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:158-178](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `ee6bddf` (main)*


## Closed loop: SAAQ τ-map exporter (#217)

`src/latent.rs` now consumes `saaq_delta_q_target`, which was previously telemetry-only. It treats the target as a desired sparsity fraction and maps it to a `gif_threshold` piecewise-linearly through `SAAQ_TAU_ANCHORS` (sparsity → threshold: 0.0→0.05, 0.25→0.31, 0.50→0.65, 0.75→1.12, 0.90→1.63, 0.95→1.97), clamped to `[0.05, 1.97]`; non-finite inputs fall back to 0.65. `SaaqTauMap` / `SaaqTauMapEntry` (`pattern`, `gif_threshold`, optional `tier`, optional `saaq_delta_q_target`) and `write_saaq_tau_map` emit a `corinth-canal/saaq-tau-map` version 1 JSON that grok-ozempic loads with `--saaq-tau-map`. corinth-canal only proposes τ values; grok-ozempic's manifest precedence decides what is applied.

```mermaid
flowchart LR
    T[saaq_delta_q_target] --> M[SAAQ_TAU_ANCHORS<br/>piecewise-linear, clamped 0.05 to 1.97]
    M --> E[SaaqTauMapEntry per tensor pattern]
    E --> W[write_saaq_tau_map]
    W --> J[corinth-canal/saaq-tau-map v1 JSON]
    J --> G[grok-ozempic --saaq-tau-map<br/>precision::resolve_threshold]
```
