# Corinth Canal

![Two distinct streams of colored pulses crossing a narrow engineered canal lock and leaving as a single orderly stream](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/corinth-canal?branch=main)

Single-crate reference implementation of the `rmems` SNN-logic quantization bridge: telemetry encoder, spiking hidden layer, projector, GGUF-backed routing, and SAAQ validation.

| | |
|--|--|
| **Version** | 0.2.0 |
| **Pipeline sources checked at** | [`0a49dc1`](https://github.com/rmems/corinth-canal/commit/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e) |
| **Original DeepWiki export** | `8e11dd68` · 2026-07-29T01:08:38.597886 |
| **Pipeline overview refreshed** | 2026-11-29 |
| **License** | Apache-2.0 OR MIT |
| **Repo** | https://github.com/rmems/corinth-canal |
| **Live wiki** | https://github.com/rmems/corinth-canal/wiki |
| **DeepWiki** | [Public index](https://deepwiki.com/rmems/corinth-canal) |

## Attribution

- **Maintained by:** Grok Build: Grok 4.5 (high)
- **Primary outline source:** Devin DeepWiki (Devin AI) — exported and mirrored into this GitHub wiki
- **Package revision used for the original outline:** https://github.com/rmems/corinth-canal @ `b5acf60` (v0.2.0)

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Short hub map |
| [Overview](1-Overview) | DeepWiki §1 |
| [Getting Started](1.1-Getting-Started) | DeepWiki §1.1 |
| [Pipeline Architecture](1.2-Pipeline-Architecture) | DeepWiki §1.2 |
| [Core SNN Components](2-Core-SNN-Components) | DeepWiki §2 |
| [MoE Router and Checkpoint Layer](3-MoE-Router-and-Checkpoint-Layer) | DeepWiki §3 |
| [GPU Acceleration Layer](4-GPU-Acceleration-Layer) | DeepWiki §4 |
| [SAAQ Latent Calibration](5-SAAQ-Latent-Calibration) | DeepWiki §5 |
| [Glossary](10-Glossary) | DeepWiki §10 |

## Quick orientation

```text
TelemetrySnapshot
       |
       v  TelemetryEncoder / project_snapshot_current (GPU)
ternary telemetry events (+1 / 0 / -1)
       |
       v  SignedSplitBankBridge / GPU input_spikes
input spike train → GIF funnel → projector → MoE router / SAAQ
```

See [Getting Started](1.1-Getting-Started) and [Pipeline Architecture](1.2-Pipeline-Architecture).

## Read the pipeline by stage

| Stage | Where to look |
|-------|---------------|
| Telemetry and CPU funnel | [Telemetry Encoding](2.1-Telemetry-Encoding) and [GIF Hidden Layer](2.2-GIF-Hidden-Layer-Funnel) cover `TelemetryEncoder`, the signed split-bank bridge, and the sparse GIF layer. See [`src/telemetry.rs`](https://github.com/rmems/corinth-canal/blob/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e/src/telemetry.rs) and [`src/funnel.rs`](https://github.com/rmems/corinth-canal/blob/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e/src/funnel.rs). |
| GPU temporal path | [GPU Temporal Simulation](4.3-GPU-Temporal-Simulation) follows `project_snapshot_current`, the `input_spikes` buffer, and `gif_step_weighted_tick`. The [crate overview](https://github.com/rmems/corinth-canal/blob/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e/src/lib.rs) maps these stages to their CPU counterparts. |
| Embedding and routing | The [projector](2.3-Projector-Spike-to-Embedding) maps hidden-layer activity to a 2,048-dimensional embedding. The [router](3.1-Router-API) selects experts and emits weights and routed hidden state. See [`src/projector.rs`](https://github.com/rmems/corinth-canal/blob/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e/src/projector.rs) and [`src/moe/routing.rs`](https://github.com/rmems/corinth-canal/blob/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e/src/moe/routing.rs). |
| Latent calibration | [SAAQ Latent Calibration](5-SAAQ-Latent-Calibration) covers legacy and v1.5 updates over pipeline activity and routing output, plus the latent CSV export. See [`src/latent.rs`](https://github.com/rmems/corinth-canal/blob/0a49dc110f7cfcbb0e4ffd2ca622bc34295c915e/src/latent.rs). |

[DeepWiki pipeline walkthrough](https://deepwiki.com/search/efc78722-32db-4c88-a7bf-40f709c6979c)

## All pages

### [Overview](1-Overview)

- [Getting Started](1.1-Getting-Started)
- [Pipeline Architecture](1.2-Pipeline-Architecture)

### [Core SNN Components](2-Core-SNN-Components)

- [Telemetry Encoding](2.1-Telemetry-Encoding)
- [GIF Hidden Layer (Funnel)](2.2-GIF-Hidden-Layer-Funnel)
- [Projector — Spike-to-Embedding](2.3-Projector-Spike-to-Embedding)

### [MoE Router and Checkpoint Layer](3-MoE-Router-and-Checkpoint-Layer)

- [Router API](3.1-Router-API)
- [GGUF Checkpoint Parsing](3.2-GGUF-Checkpoint-Parsing)
- [Model-Family Adapters](3.3-Model-Family-Adapters)
- [Safetensors Inspection](3.4-Safetensors-Inspection)

### [GPU Acceleration Layer](4-GPU-Acceleration-Layer)

- [GpuAccelerator and Wrappers](4.1-GpuAccelerator-and-Wrappers)
- [CUDA Kernels](4.2-CUDA-Kernels)
- [GPU Temporal Simulation](4.3-GPU-Temporal-Simulation)

### [SAAQ Latent Calibration](5-SAAQ-Latent-Calibration)

- [SnnLatentCalibrator and Dual Calibrator](5.1-SnnLatentCalibrator-and-Dual-Calibrator)
- [SAAQ Formula Reference](5.2-SAAQ-Formula-Reference)
- [Validation Example and Artifacts](5.3-Validation-Example-and-Artifacts)

### [Example Binaries and Support Infrastructure](6-Example-Binaries-and-Support-Infrastructure)

- [Support Library](6.1-Support-Library)
- [Observability Infrastructure](6.2-Observability-Infrastructure)
- [Example Binaries Reference](6.3-Example-Binaries-Reference)

### [Model Lineup and Configuration](7-Model-Lineup-and-Configuration)

- [Local Model Configuration](7.1-Local-Model-Configuration)
- [Cloud Model Integration](7.2-Cloud-Model-Integration)

### [CI/CD and Infrastructure](8-CICD-and-Infrastructure)

- [CPU CI Pipeline](8.1-CPU-CI-Pipeline)
- [GPU CI and Docker](8.2-GPU-CI-and-Docker)
- [CUDA Validation Ladder](8.3-CUDA-Validation-Ladder)

### [Module Promotion and Project Governance](9-Module-Promotion-and-Project-Governance)

- [Promotion Rules and Module Status](9.1-Promotion-Rules-and-Module-Status)
- [Agent and Executor Tooling](9.2-Agent-and-Executor-Tooling)

### [Glossary](10-Glossary)

## Sources

- Package: https://github.com/rmems/corinth-canal @ `b5acf60` (v0.2.0) — refreshed 2026-09-16
- Devin DeepWiki: `rmems/corinth-canal` branch `main`, generated `2026-07-29T01:08:38.597886` from `8e11dd68`
- DeepWiki UI: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main
- Conventions: project `llm-wiki-skill` + `SCHEMA.md`
- Refreshed: KAI (Muse), 2026-09-16, from main @ b5acf60 (v0.2.0)

---

*Original outline refresh: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki · package tip `b5acf60`*
