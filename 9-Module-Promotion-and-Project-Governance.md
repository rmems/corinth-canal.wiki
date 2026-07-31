<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  mirrored_by=Grok Build: Grok 4.5 (high) -->

# Module Promotion and Project Governance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.codacy/codacy.yaml](https://github.com/rmems/corinth-canal/blob/main/codacy/codacy.yaml)
- [AGENTS.md](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md)
- [azure-pipelines.yml](https://github.com/rmems/corinth-canal/blob/main/azure-pipelines.yml)
- [configs/model_adapter_configs.toml](https://github.com/rmems/corinth-canal/blob/main/configs/model_adapter_configs.toml)
- [docs/MODULE_STATUS.md](https://github.com/rmems/corinth-canal/blob/main/docs/MODULE_STATUS.md)
- [manifests/known_good_runs.md](https://github.com/rmems/corinth-canal/blob/main/manifests/known_good_runs.md)
- [manifests/proven_components.toml](https://github.com/rmems/corinth-canal/blob/main/manifests/proven_components.toml)
- [scripts/populate_summary.py](https://github.com/rmems/corinth-canal/blob/main/scripts/populate_summary.py)
- [src/moe/gguf/cuda_register.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/cuda_register.rs)
- [src/moe/gguf/metadata.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/metadata.rs)
- [src/moe/gguf/mod.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/mod.rs)

</details>



This section outlines the governance framework for the `corinth-canal` repository, which serves as the single-crate reference implementation for the `rmems` SNN-logic quantization bridge [AGENTS.md:5-7](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md). To maintain research velocity while ensuring production stability, the project uses a structured promotion ladder for code graduation, machine-readable status tracking, and a strictly defined agent/executor ecosystem.

## The rmems Promotion Ladder

The project follows a four-stage promotion ladder to graduate modules from this research repository into specialized `rmems-*` crates. This process ensures that only portable, deterministic, and validated code reaches the core library ecosystem.

| Stage | Description |
| :--- | :--- |
| **reference** | Implementation works end-to-end but is not yet portable or decoupled from the reference repo [docs/PROMOTION_RULES.md:10-11](https://github.com/rmems/corinth-canal/blob/main/docs/PROMOTION_RULES.md). |
| **stabilizing** | API surface is stable and covered by at least one blessed run, but still depends on unpromoted helpers [docs/PROMOTION_RULES.md:12-14](https://github.com/rmems/corinth-canal/blob/main/docs/PROMOTION_RULES.md). |
| **proven** | Component has passed the full model-family matrix and GPU determinism checks [docs/PROMOTION_RULES.md:15-16](https://github.com/rmems/corinth-canal/blob/main/docs/PROMOTION_RULES.md). |
| **frozen** | Code is moved to its target `rmems` crate; `corinth-canal` maintains a read-only reference copy [docs/PROMOTION_RULES.md:17-18](https://github.com/rmems/corinth-canal/blob/main/docs/PROMOTION_RULES.md). |

### Promotion Status and Code Mapping

The following diagram bridges the logical promotion stages to specific code entities and their target destinations in the `rmems` ecosystem.

**Diagram: Promotion Path for Core Entities**
```mermaid
graph TD
    subgraph "NaturalLanguageSpace (Promotion Status)"
        REF["reference"]
        STB["stabilizing"]
        PRV["proven"]
        FRZ["frozen"]
    end

    subgraph "CodeEntitySpace (corinth-canal)"
        CORE["src/model/core.rs"]
        TEMP["src/model/temporal.rs"]
        MOE["src/moe/mod.rs"]
        GPU["src/gpu/"]
        LAT["src/latent.rs"]
        PROJ["src/projector.rs"]
        FUNNEL["src/funnel.rs"]
        GGUF["src/moe/gguf/"]
    end

    subgraph "TargetRepositorySpace (rmems-*) "
        R_MODEL["rmems-model"]
        R_MOE["rmems-moe"]
        R_GPU["rmems-gpu"]
        R_LATENT["rmems-latent"]
        R_PROJ["rmems-projector"]
        R_FUNNEL["rmems-funnel"]
    end

    CORE -- "Current Status" --> REF
    TEMP -- "Current Status" --> STB
    MOE -- "Current Status" --> STB
    GPU -- "Current Status" --> REF
    LAT -- "Current Status" --> STB
    PROJ -- "Current Status" --> STB
    FUNNEL -- "Current Status" --> REF
    GGUF -- "Current Status" --> REF

    CORE -- "Graduates To" --> R_MODEL
    TEMP -- "Graduates To" --> R_MODEL
    MOE -- "Graduates To" --> R_MOE
    GPU -- "Graduates To" --> R_GPU
    LAT -- "Graduates To" --> R_LATENT
    PROJ -- "Graduates To" --> R_PROJ
    FUNNEL -- "Graduates To" --> R_FUNNEL
    GGUF -- "Graduates To" --> R_MOE

    STB -- "Criteria: Matrix Green + Determinism" --> PRV
    PRV -- "Action: Move to Crate" --> FRZ
```
Sources: [docs/MODULE_STATUS.md:9-24](https://github.com/rmems/corinth-canal/blob/main/docs/MODULE_STATUS.md), [manifests/proven_components.toml:8-98](https://github.com/rmems/corinth-canal/blob/main/manifests/proven_components.toml), [docs/PROMOTION_RULES.md:8-19](https://github.com/rmems/corinth-canal/blob/main/docs/PROMOTION_RULES.md)

For details on specific criteria such as the router-family matrix and GPU determinism requirements, see [Promotion Rules and Module Status](9.1-Promotion-Rules-and-Module-Status).

## Governance Artifacts

The repository maintains several files to track the health and "proven" status of the system:

*   **`manifests/proven_components.toml`**: A machine-readable mirror of the module status table, tracking the path, status, and target repo for every component [manifests/proven_components.toml:1-6](https://github.com/rmems/corinth-canal/blob/main/manifests/proven_components.toml).
*   **`manifests/known_good_runs.md`**: A log of blessed run IDs, including the checkpoint slug, telemetry source, and SAAQ rule used [manifests/known_good_runs.md:1-16](https://github.com/rmems/corinth-canal/blob/main/manifests/known_good_runs.md). It tracks determinism status (e.g., `matched`) and repeat counts [manifests/known_good_runs.md:30-35](https://github.com/rmems/corinth-canal/blob/main/manifests/known_good_runs.md).
*   **`docs/MODULE_STATUS.md`**: The human-readable source of truth for current module maturity, including known blockers like machine-local discovery roots or `build.rs` portability [docs/MODULE_STATUS.md:1-37](https://github.com/rmems/corinth-canal/blob/main/docs/MODULE_STATUS.md).
*   **`configs/model_adapter_configs.toml`**: Static per-family metadata used by the matrix validator to verify policies for `router_policy`, `norm_policy`, and `expert_policy` [configs/model_adapter_configs.toml:1-19](https://github.com/rmems/corinth-canal/blob/main/configs/model_adapter_configs.toml).
*   **`azure-pipelines.yml`**: Provides redundant CPU verification on self-hosted Linux for `main` branch pushes to ensure cross-environment stability [azure-pipelines.yml:1-32](https://github.com/rmems/corinth-canal/blob/main/azure-pipelines.yml).

## Agent and Executor Tooling

The project enforces a strict policy on the use of AI agents and execution environments to ensure code safety and maintainability. This policy prevents the introduction of machine-local paths and ensures that all contributors use a consistent set of validated tools [AGENTS.md:71-79](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md).

### Tooling Hierarchy
*   **Primary Executor**: `Codex` is the primary executor for repository tasks and implementation work [AGENTS.md:28-29](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md).
*   **Memory Backbone**: `Hermes Agents` and `GitHub Copilot` are approved for planning, recall, and review support [AGENTS.md:31-35](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md).
*   **IDE Agents**: `Antigravity` and `Zed` are the approved IDE-integrated tools [AGENTS.md:37-41](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md).
*   **Fallback Executors**: Includes `Opencode`, `Kilo`, `Cline`, and `Gemini CLI` [AGENTS.md:42-47](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md).
*   **Experimental Tooling**: `Goose Agent`, `OpenClaw`, and `Blocks` are treated as non-default, experimental paths [AGENTS.md:49-56](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md).

**Diagram: Tooling and Configuration Association**
```mermaid
graph LR
    subgraph "AgentTooling"
        CODEX["Codex (Primary)"]
        KILO["Kilo (Fallback)"]
        HERMES["Hermes/Copilot"]
    end

    subgraph "ConfigurationEntities"
        C_FILE[".codex"]
        K_FILE[".kilo"]
        ENV[".env.local"]
    end

    subgraph "ProjectPolicies"
        NON_NEG["Non-negotiable Rules"]
        PROM_R["Promotion Rules"]
    end

    CODEX -.-> C_FILE
    KILO -.-> K_FILE
    CODEX -- "Adheres To" --> NON_NEG
    KILO -- "Adheres To" --> NON_NEG
    HERMES -- "Assists with" --> PROM_R
```
Sources: [AGENTS.md:24-56](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md), [AGENTS.md:83-101](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md)

For details on the full agent ecosystem and configuration files, see [Agent and Executor Tooling](9.2-Agent-and-Executor-Tooling).

## Child Pages
- [Promotion Rules and Module Status](9.1-Promotion-Rules-and-Module-Status) — Detailed promotion criteria: router-family matrix green, dual-SAAQ parity, GPU determinism check, CSV schema freeze, and per-module status table (reference/stabilizing/proven/frozen).
- [Agent and Executor Tooling](9.2-Agent-and-Executor-Tooling) — The approved agent ecosystem, including primary/fallback executors (Codex, Kilo, etc.), experimental tooling policies (Goose, Blocks), and the `.codex`/`.kilo` configuration files.

Sources: [docs/PROMOTION_RULES.md:1-52](https://github.com/rmems/corinth-canal/blob/main/docs/PROMOTION_RULES.md), [AGENTS.md:1-101](https://github.com/rmems/corinth-canal/blob/main/AGENTS.md), [docs/MODULE_STATUS.md:1-37](https://github.com/rmems/corinth-canal/blob/main/docs/MODULE_STATUS.md), [manifests/known_good_runs.md:1-51](https://github.com/rmems/corinth-canal/blob/main/manifests/known_good_runs.md), [azure-pipelines.yml:1-125](https://github.com/rmems/corinth-canal/blob/main/azure-pipelines.yml)

---

*Last updated: 2026-07-30*
*Updated by: Grok Build: Grok 4.5 (high)*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `cb57fce` (main @ 0.1.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
