<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# Core SNN Components

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/latent.rs](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)
- [src/lib.rs](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs)
- [src/projector.rs](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs)
- [src/telemetry.rs](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs)

</details>



This section provides an overview of the Spiking Neural Network (SNN) building blocks within `corinth-canal`. The SNN architecture is designed to transform high-frequency hardware telemetry into a sparse temporal representation, which is then projected into a dense embedding space suitable for Mixture-of-Experts (MoE) routing.

The SNN logic is implemented with dual-path support: a reference CPU implementation for deterministic research and a high-performance CUDA implementation for real-time inference [src/lib.rs:11-32](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs).

## Pipeline Overview

The SNN pipeline follows a "Funnel" architecture, narrowing raw telemetry data through a series of transformations:

1.  **Telemetry Encoding**: Conversion of float-based metrics into ternary events (+1, 0, -1) via `TelemetryEncoder` [src/telemetry.rs:20-47](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs).
2.  **Input Bridge**: Expansion of ternary events into binary spike trains across a spatial bank using `SignedSplitBankBridge` [src/funnel.rs:33-72](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs).
3.  **Hidden Layer**: Processing spikes through a `SparseGifHiddenLayer` population using Generalized Integrate-and-Fire (GIF) dynamics [src/funnel.rs:74-85](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs).
4.  **Projection**: Mapping sparse hidden activity to a dense `EMBEDDING_DIM` (2048) vector for the `Router` [src/projector.rs:2-7](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs), [src/types.rs:29-29](https://github.com/rmems/corinth-canal/blob/main/src/types.rs).
5.  **Latent Calibration**: Monitoring SNN health and signal-to-activity alignment via `SnnLatentCalibrator` and SAAQ rules [src/latent.rs:46-52](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs), [src/latent.rs:73-131](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs).

### SNN Data Flow Diagram

```mermaid
graph TD
    subgraph "Telemetry Space"
        TS["TelemetrySnapshot"]
    end

    subgraph "Encoding Space"
        TE["TelemetryEncoder::encode()"]
        SSB["SignedSplitBankBridge::expand()"]
    end

    subgraph "Neural Space (The Funnel)"
        GIF["SparseGifHiddenLayer"]
        subgraph "Neuron Dynamics"
            MP["membrane: Vec<f32>"]
            AD["adaptation: Vec<f32>"]
        end
    end

    subgraph "Latent Space"
        PRJ["Projector"]
        EMB["EMBEDDING_DIM (2048)"]
        CAL["SnnLatentCalibrator::observe()"]
    end

    TS --> TE
    TE -- "[i8; 4] Ternary" --> SSB
    SSB -- "Input Spikes" --> GIF
    GIF --> MP
    GIF --> AD
    MP & AD -- "FunnelActivity" --> PRJ
    MP & AD -- "FunnelActivity" --> CAL
    PRJ --> EMB
```
Sources: [src/lib.rs:13-32](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs), [src/funnel.rs:207-222](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs), [src/types.rs:29-29](https://github.com/rmems/corinth-canal/blob/main/src/types.rs), [src/funnel.rs:74-85](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs), [src/latent.rs:73-78](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

---

## Telemetry Encoding

The `TelemetryEncoder` serves as the entry point for the SNN. It monitors a `TelemetrySnapshot` containing `gpu_temp_c`, `gpu_power_w`, `cpu_tctl_c`, and `cpu_package_power_w` [src/telemetry.rs:21-26](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs), [src/types.rs:89-91](https://github.com/rmems/corinth-canal/blob/main/src/types.rs). It uses a delta-encoding scheme where a spike is only emitted if the change in a metric exceeds a configured threshold [src/telemetry.rs:34-44](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs).

The resulting `[i8; 4]` ternary events are then processed by the `SignedSplitBankBridge`. This bridge expands the 4 telemetry channels into a larger spatial bank of `FUNNEL_INPUT_NEURONS` (2048), separating positive (+1) and negative (-1) deltas into distinct spiking channels to preserve polarity in the spike train [src/funnel.rs:41-52](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs), [src/funnel.rs:5-5](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs).

For details, see [Telemetry Encoding](2.1-Telemetry-Encoding).

### Code Entity Map: Encoding

```mermaid
graph LR
    subgraph "src/telemetry.rs"
        Encoder["TelemetryEncoder"]
        EncodeFn["encode(&mut self, snap: &TelemetrySnapshot) -> [i8; 4]"]
    end

    subgraph "src/funnel.rs"
        Bridge["SignedSplitBankBridge"]
        ExpandFn["expand(&self, ternary: [i8; 4], snn_steps: usize) -> Vec<Vec<usize>>"]
    end

    EncodeFn --> Bridge
    Bridge --> ExpandFn
```
Sources: [src/telemetry.rs:5-48](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs), [src/funnel.rs:33-72](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs)

---

## GIF Hidden Layer (Funnel)

The core of the SNN is the `SparseGifHiddenLayer`, often referred to as the "Funnel". It implements a **Generalized Integrate-and-Fire (GIF)** neuron model which extends standard LIF models with an adaptation term to simulate neural fatigue and spike-frequency adaptation [src/funnel.rs:74-85](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs). 

Key characteristics include:
*   **Dimensions**: It maps `FUNNEL_INPUT_NEURONS` (2048) to `FUNNEL_HIDDEN_NEURONS` (2048) [src/funnel.rs:5-6](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs).
*   **Sparsity**: Each hidden neuron has a fixed fan-in defined by `GIF_FAN_IN = 4`, connected to the input layer via pseudo-randomly generated `weight_indices` [src/funnel.rs:9-10](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs), [src/funnel.rs:93-121](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs).
*   **Dynamics**: The model tracks `membrane` potential and `adaptation` [src/funnel.rs:126-127](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs). When `membrane` exceeds a threshold (modified by `adaptation_scale`), the neuron spikes and the membrane is reset by `reset_ratio` [src/funnel.rs:169-176](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs).

On GPU, this logic is accelerated via the `gif_step_weighted` kernel to handle high-speed temporal simulation [src/lib.rs:22-23](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs).

For details, see [GIF Hidden Layer (Funnel)](2.2-GIF-Hidden-Layer-Funnel).

---

## Projector — Spike-to-Embedding

The `Projector` is the final stage of the SNN logic. Its responsibility is to take the high-dimensional, sparse activity of the hidden layer (`FunnelActivity`) and compress it into a dense vector of size `EMBEDDING_DIM` (2048) [src/projector.rs:2-7](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs), [src/types.rs:29-29](https://github.com/rmems/corinth-canal/blob/main/src/types.rs).

This transformation allows the SNN's temporal state to interface with standard LLM MoE routers. The projector is a **learned linear layer** that can operate in multiple `ProjectionModes` such as `RateSum` (accumulating spikes), `TemporalHistogram`, `MembraneSnapshot`, or `SpikingTernary` [src/projector.rs:11-16](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs), [src/projector.rs:49-56](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs).

For details, see [Projector — Spike-to-Embedding](2.3-Projector-Spike-to-Embedding).

### Component Interaction Table

| Component | Input Type | Output Type | Key File |
| :--- | :--- | :--- | :--- |
| `TelemetryEncoder` | `TelemetrySnapshot` | `[i8; 4]` (Ternary) | [src/telemetry.rs:5-48](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs) |
| `SignedSplitBankBridge` | `[i8; 4]` | `Vec<Vec<usize>>` (Input Spikes) | [src/funnel.rs:33-72](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs) |
| `SparseGifHiddenLayer` | Input Spikes | `FunnelActivity` (Spikes + Potentials) | [src/funnel.rs:74-199](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs) |
| `Projector` | `FunnelActivity` | `Vec<f32>` (Dense Embedding) | [src/projector.rs:100-137](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs) |
| `SnnLatentCalibrator` | `FunnelActivity` + `ModelOutput` | `SnnLatentSnapshot` | [src/latent.rs:73-131](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs) |

Sources: [src/lib.rs:13-32](https://github.com/rmems/corinth-canal/blob/main/src/lib.rs), [src/telemetry.rs:20-47](https://github.com/rmems/corinth-canal/blob/main/src/telemetry.rs), [src/funnel.rs:5-6](https://github.com/rmems/corinth-canal/blob/main/src/funnel.rs), [src/projector.rs:148-167](https://github.com/rmems/corinth-canal/blob/main/src/projector.rs), [src/latent.rs:73-131](https://github.com/rmems/corinth-canal/blob/main/src/latent.rs)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
