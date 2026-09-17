<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# Model Lineup and Configuration

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [configs/local_gguf_lineup.template.toml](https://github.com/rmems/corinth-canal/blob/main/configs/local_gguf_lineup.template.toml)
- [configs/local_safetensors_lineup.template.toml](https://github.com/rmems/corinth-canal/blob/main/configs/local_safetensors_lineup.template.toml)
- [configs/saaq_cloud_lineup.toml](https://github.com/rmems/corinth-canal/blob/main/configs/saaq_cloud_lineup.toml)
- [docs/model_lineup.md](https://github.com/rmems/corinth-canal/blob/main/docs/model_lineup.md)

</details>



The `corinth-canal` project manages a diverse array of Mixture-of-Experts (MoE) and dense models across different runtimes and storage formats. This management is centralized through TOML-based "lineup" configurations that define model identity, architectural families, and execution targets. The system supports local GGUF checkpoints, local Safetensors directories, and cloud-hosted models delegated to external providers.

### Model Lineup Overview

Model management is partitioned by the execution environment and file format. Each model entry typically requires a `slug` (a unique, directory-safe identifier) and a `family` (used to map tensor names via `ModelAdapter`).

| Category | Format | Config File | Primary Use Case |
| :--- | :--- | :--- | :--- |
| **Local GGUF** | `.gguf` | `configs/local_gguf_lineup.template.toml` | Local SAAQ calibration and SNN-logic research. |
| **Local Safetensors** | `.safetensors` | `configs/safetensors_lineup.toml` | Manifest generation and architectural inspection. |
| **Cloud Models** | API/Remote | `configs/saaq_cloud_lineup.toml` | Large-scale MoE validation via Dioscuri-Cloud. |

### System Entity Mapping

The following diagram illustrates how natural language configuration concepts map to specific code entities and file structures within the repository.

**Lineup Configuration to Code Entity Map**
```mermaid
graph TD
    subgraph "Natural_Language_Space"
        A["Model Slug"]
        B["Model Family"]
        C["Local Path"]
        D["Cloud Provider"]
        E["Experiment Run"]
    end

    subgraph "Code_Entity_Space"
        F["CloudModelSpec"]
        G["ModelAdapter"]
        H["ValidationModelSpec"]
        I["local_gguf_lineup.template.toml"]
        J["matrix.toml"]
    end

    A --- H
    B --- G
    C --- I
    D --- F
    E --- J
    G --- H
    J --- G
```
Sources: [configs/local_gguf_lineup.template.toml:8-11](https://github.com/rmems/corinth-canal/blob/main/configs/local_gguf_lineup.template.toml), [configs/saaq_cloud_lineup.toml:43-52](https://github.com/rmems/corinth-canal/blob/main/configs/saaq_cloud_lineup.toml)

---

### Local Model Configuration

Local models are primarily managed as GGUF files or Safetensors shards. GGUF models are used for active SNN routing simulation, while Safetensors support is focused on manifest generation and structural verification.

*   **GGUF Lineup**: Defined in `configs/local_gguf_lineup.template.toml`. It maps slugs like `zaya1_8b_q8_0` to absolute filesystem paths [configs/local_gguf_lineup.template.toml:8-11](https://github.com/rmems/corinth-canal/blob/main/configs/local_gguf_lineup.template.toml).
*   **Safetensors Lineup**: Managed via a template system (`configs/local_safetensors_lineup.template.toml`). Users copy this to a gitignored `safetensors_lineup.toml` to define local paths for multi-shard models like `OLMoE-1B-7B` [configs/local_safetensors_lineup.template.toml:26-31](https://github.com/rmems/corinth-canal/blob/main/configs/local_safetensors_lineup.template.toml).
*   **Discovery Roots**: Conventionally, models are stored in `~/.models/gguf/` or `~/Downloads/SNN_Quantization/` [configs/local_gguf_lineup.template.toml:6-30](https://github.com/rmems/corinth-canal/blob/main/configs/local_gguf_lineup.template.toml).
*   **Family Classification**: Supported families include `olmoe`, `qwen3_moe`, `gemma4`, `deepseek2`, `llama_moe`, `zaya`, `glm4`, and others [configs/local_safetensors_lineup.template.toml:15-18](https://github.com/rmems/corinth-canal/blob/main/configs/local_safetensors_lineup.template.toml).

For detailed setup of local paths and adapter mappings, see **[Local Model Configuration](7.1-Local-Model-Configuration)**.

Sources: [configs/local_gguf_lineup.template.toml:1-55](https://github.com/rmems/corinth-canal/blob/main/configs/local_gguf_lineup.template.toml), [configs/local_safetensors_lineup.template.toml:1-80](https://github.com/rmems/corinth-canal/blob/main/configs/local_safetensors_lineup.template.toml)

---

### Cloud Model Integration

Cloud models allow `corinth-canal` to validate SAAQ logic against massive MoE architectures (e.g., DeepSeek-V4-Flash, Grok-1) without requiring local VRAM for weights.

*   **Delegation**: Execution is delegated to **Dioscuri-Cloud**. `corinth-canal` carries metadata stubs for fail-fast validation but does not provision resources [configs/saaq_cloud_lineup.toml:5-9](https://github.com/rmems/corinth-canal/blob/main/configs/saaq_cloud_lineup.toml).
*   **Metadata**: The `saaq_cloud_lineup.toml` records `cloud_model_id`, `architecture`, and `provider_format` (e.g., `safetensors`) [configs/saaq_cloud_lineup.toml:43-52](https://github.com/rmems/corinth-canal/blob/main/configs/saaq_cloud_lineup.toml).
*   **Integration Status**: Parsing helpers like `load_cloud_lineup` and `cloud_execution_guard` are implemented in the support library but not yet invoked by the primary calibration runner [configs/saaq_cloud_lineup.toml:11-15](https://github.com/rmems/corinth-canal/blob/main/configs/saaq_cloud_lineup.toml).

For details on cloud provider formats and environment requirements, see **[Cloud Model Integration](7.2-Cloud-Model-Integration)**.

Sources: [configs/saaq_cloud_lineup.toml:1-210](https://github.com/rmems/corinth-canal/blob/main/configs/saaq_cloud_lineup.toml)

---

### Model Onboarding and Verification

Before a model is added to any lineup, it must pass a verification gate to ensure architectural compatibility. This involves checking the model family against supported adapters like `olmoe`, `qwen3_moe`, or `deepseek2` [configs/local_safetensors_lineup.template.toml:16-18](https://github.com/rmems/corinth-canal/blob/main/configs/local_safetensors_lineup.template.toml). The onboarding process is structured in batches (e.g., Batch A for local GGUF, Batch C for cloud stubs) to manage the rollout of new research targets [docs/model_lineup.md:11-49](https://github.com/rmems/corinth-canal/blob/main/docs/model_lineup.md).

**Onboarding Workflow**
```mermaid
sequenceDiagram
    participant User
    participant Probe as "safetensors_manifest"
    participant Config as "Lineup TOML"
    participant Adapter as "ModelAdapter"

    User->>Probe: Run manifest on checkpoint
    Probe-->>User: Confirm architecture & tensor names
    User->>Adapter: Ensure family is supported
    User->>Config: Add slug, family, and path
    Note over User, Config: Model ready for SAAQ campaign
```

Every onboarding issue must carry specific metadata including provider ID, architecture (Dense vs MoE), parameter counts, and required environment variables for cloud targets [docs/model_lineup.md:64-82](https://github.com/rmems/corinth-canal/blob/main/docs/model_lineup.md).

Sources: [configs/local_safetensors_lineup.template.toml:8-11](https://github.com/rmems/corinth-canal/blob/main/configs/local_safetensors_lineup.template.toml), [docs/model_lineup.md:1-82](https://github.com/rmems/corinth-canal/blob/main/docs/model_lineup.md)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
