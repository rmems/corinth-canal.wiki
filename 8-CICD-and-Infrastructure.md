<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# CI/CD and Infrastructure

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/ci.yml](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml)
- [.github/workflows/docker-build.yml](https://github.com/rmems/corinth-canal/blob/main/github/workflows/docker-build.yml)
- [.github/workflows/gpu-tests.yml](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml)
- [.github/workflows/sentry-release.yml](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml)
- [Dockerfile](https://github.com/rmems/corinth-canal/blob/main/Dockerfile)
- [LICENSE-APACHE](https://github.com/rmems/corinth-canal/blob/main/LICENSE-APACHE)

</details>



This section provides a high-level overview of the automation, validation, and containerization strategies used in the `corinth-canal` repository. The infrastructure is designed to handle heterogeneous hardware requirements, ranging from standard GitHub-hosted CPU runners to specialized self-hosted GPU environments equipped with Blackwell-class hardware (`sm_120`).

The pipeline ensures that every commit is validated for code quality, architectural correctness, and performance across both CPU and GPU execution paths.

### Pipeline Overview

The `corinth-canal` CI/CD system is split across several GitHub Actions workflows, each targeting a specific validation tier.

| Workflow | Purpose | Runner Type |
| :--- | :--- | :--- |
| `CI (CPU)` | Linting, formatting, unit testing, and coverage. | GitHub-hosted & Self-hosted Ryzen |
| `GPU CUDA Build Validation` | CUDA kernel compilation and example validation. | Self-hosted RTX 5080 |
| `Docker Build` | Containerization and GHCR publishing. | Self-hosted GPU Runner |
| `Sentry Release` | Release finalization and commit tracking. | GitHub-hosted |

---

### CPU CI Pipeline
The primary entry point for code quality is the `ci.yml` workflow. It enforces a strict `no-default-features` build policy to ensure that the core library remains portable and that optional dependencies (like CUDA) do not leak into the base CPU implementation [github/workflows/ci.yml:51](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L51).

*   **Linting & Formatting:** Enforces `rustfmt` and `clippy` (denying warnings) on every PR [github/workflows/ci.yml:44-48](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L44-L48).
*   **Coverage:** Uses `cargo-llvm-cov` to generate reports uploaded to Codecov [github/workflows/ci.yml:56-62](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L56-L62).
*   **Heavy Testing:** A specialized `cpu-tests-ryzen` job runs on self-hosted hardware for more intensive test suites that exceed standard GitHub runner timeouts [github/workflows/ci.yml:79-88](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L79-L88).
*   **Security:** Implements a "Fork Guard" pattern to prevent unauthorized code execution on self-hosted Ryzen hardware from external PRs [github/workflows/ci.yml:82-87](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L82-L87).

For details on security patterns and build policies, see [CPU CI Pipeline](8.1-CPU-CI-Pipeline).

**Sources:** [github/workflows/ci.yml:1-102](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L1-L102)

---

### GPU CI and Docker
Because the project targets the `sm_120` architecture (RTX 5080 / Blackwell), standard cloud CI runners are insufficient. The `gpu-tests.yml` workflow utilizes a self-hosted runner named `ShipOfTheseus` to perform hardware-aware validation [github/workflows/gpu-tests.yml:17](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L17).

*   **CUDA Validation:** Verifies that the environment meets the `CUDA 13.2` requirement [github/workflows/gpu-tests.yml:36-44](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L36-L44).
*   **Dockerized Compilation:** To ensure toolchain consistency, CUDA targets are compiled inside a pinned `nvidia/cuda:13.2.0-devel-ubuntu22.04` container [github/workflows/gpu-tests.yml:49-66](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L49-L66).
*   **Containerization:** The `Dockerfile` implements a multi-stage build producing a slim runtime image containing the `gpu_smoke_test` entrypoint [Dockerfile:4-36](https://github.com/rmems/corinth-canal/blob/main/Dockerfile#L4-L36).
*   **Publishing:** Images are published to the GitHub Container Registry (GHCR) upon successful merges to `main` [github/workflows/docker-build.yml:50-63](https://github.com/rmems/corinth-canal/blob/main/github/workflows/docker-build.yml#L50-L63).
*   **Build System:** The `build.rs` script manages the compilation of CUDA kernels (e.g., `spiking_network.cu`) into fatbins targeting `sm_120`.

For details on the GPU runners and container architecture, see [GPU CI and Docker](8.2-GPU-CI-and-Docker).

**Sources:** [github/workflows/gpu-tests.yml:1-99](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L1-L99), [Dockerfile:1-37](https://github.com/rmems/corinth-canal/blob/main/Dockerfile#L1-L37), [github/workflows/docker-build.yml:1-70](https://github.com/rmems/corinth-canal/blob/main/github/workflows/docker-build.yml#L1-L70)

---

### Sentry Release Workflow
The `sentry-release.yml` workflow manages the observability lifecycle by creating new releases in Sentry. It is triggered automatically upon the successful completion of the `CI (CPU)` workflow on the `main` branch [github/workflows/sentry-release.yml:4-8](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml#L4-L8).

*   **Version Tracking:** Releases are tagged using the `corinth-canal@<short-sha>` format [github/workflows/sentry-release.yml:64](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml#L64).
*   **Commit Integration:** Automatically associates commits with the release to improve issue triaging [github/workflows/sentry-release.yml:66](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml#L66).
*   **CLI Security:** The workflow installs a pinned version of `sentry-cli` (v3.4.0) and verifies its SHA256 checksum before execution [github/workflows/sentry-release.yml:46-59](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml#L46-L59).

**Sources:** [github/workflows/sentry-release.yml:1-68](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml#L1-L68)

---

### CUDA Validation Ladder
Validation of the SNN kernels follows a tiered "Ladder" approach to ensure stability. This ranges from basic environment sanity to deep inspection of GPU temporal simulation.

*   **Tier 0-1:** Basic host/GPU connectivity (via `nvidia-smi`) and repository-native `gpu_smoke_test` [Dockerfile:36](https://github.com/rmems/corinth-canal/blob/main/Dockerfile#L36).
*   **Tier 2-3:** Automated memory safety checks and performance profiling using Compute Sanitizer and Nsight.

For details on the promotion criteria and the full 5-tier validation procedure, see [CUDA Validation Ladder](8.3-CUDA-Validation-Ladder).

---

### Infrastructure Topology

The following diagram bridges the high-level CI workflows to the specific code entities and hardware runners they manage.

**CI/CD Entity Mapping**
```mermaid
graph TD
    subgraph "GitHub Actions Cloud"
        CI_YML[".github/workflows/ci.yml"] -->|triggers| GITHUB_JOB["cpu-tests-github"]
        SENTRY_YML[".github/workflows/sentry-release.yml"] -->|monitors| CI_YML
    end

    subgraph "Self-Hosted Infrastructure"
        subgraph "Ryzen Runner [Linux, X64, ryzen]"
            GITHUB_JOB -->|needs| RYZEN_JOB["cpu-tests-ryzen"]
            RYZEN_JOB -->|runs| CARGO_TEST["cargo test --all-targets"]
        end

        subgraph "ShipOfTheseus [RTX 5080, sm_120]"
            GPU_YML[".github/workflows/gpu-tests.yml"] -->|runs| CUDA_DOCKER["nvidia/cuda:13.2.0-devel"]
            DOCKER_YML[".github/workflows/docker-build.yml"] -->|builds| DOCKERFILE["Dockerfile"]
            CUDA_DOCKER -->|validates| CARGO_LIB_CUDA["cargo test --lib --features cuda"]
            DOCKERFILE -->|entrypoint| SMOKE_TEST["gpu_smoke_test"]
        end
    end

    DOCKER_YML -->|publishes| GHCR["ghcr.io/rmems/corinth-canal"]
    SENTRY_YML -->|creates| SENTRY_REL["Sentry Release Entity"]

    style SMOKE_TEST stroke-dasharray: 5 5
```
**Sources:** [github/workflows/ci.yml:19-88](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L19-L88), [github/workflows/gpu-tests.yml:16-27](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L16-L27), [github/workflows/docker-build.yml:25-29](https://github.com/rmems/corinth-canal/blob/main/github/workflows/docker-build.yml#L25-L29), [Dockerfile:36](https://github.com/rmems/corinth-canal/blob/main/Dockerfile#L36), [github/workflows/sentry-release.yml:4-8](https://github.com/rmems/corinth-canal/blob/main/github/workflows/sentry-release.yml#L4-L8)

---

### Security and Concurrency
The infrastructure enforces strict security boundaries and resource management to protect self-hosted assets.

*   **Fork Guard:** Both CPU and GPU self-hosted jobs use a `Fork Guard` check to ensure `github.event.pull_request.head.repo.full_name == github.repository` [github/workflows/ci.yml:87](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L87), [github/workflows/gpu-tests.yml:22](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L22), [github/workflows/docker-build.yml:28](https://github.com/rmems/corinth-canal/blob/main/github/workflows/docker-build.yml#L28).
*   **Concurrency Control:** Workflows use `concurrency` groups to cancel in-progress runs on the same branch, except for GPU/Docker tasks where `cancel-in-progress: false` is set to avoid leaving stale build artifacts or partial container layers [github/workflows/ci.yml:12-14](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L12-L14), [github/workflows/gpu-tests.yml:7-9](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L7-L9), [github/workflows/docker-build.yml:10-12](https://github.com/rmems/corinth-canal/blob/main/github/workflows/docker-build.yml#L10-L12).

**Security and Concurrency Mapping**
```mermaid
graph LR
    subgraph "Workflow Policies"
        FORK_GUARD["Fork Guard Check"]
        CONC_GROUP["Concurrency Group"]
    end

    subgraph "Code Entities"
        FORK_GUARD -->|validates| REPO_NAME["github.repository"]
        CONC_GROUP -->|manages| REF_NAME["github.ref"]
    end

    subgraph "Runners"
        REPO_NAME -->|allows| RYZEN["ryzen-runner"]
        REPO_NAME -->|allows| SHIP_OF_THESEUS["gpu-runner"]
    end
```
**Sources:** [github/workflows/ci.yml:12-14](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L12-L14), [github/workflows/ci.yml:85-87](https://github.com/rmems/corinth-canal/blob/main/github/workflows/ci.yml#L85-L87), [github/workflows/gpu-tests.yml:7-9](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L7-L9), [github/workflows/gpu-tests.yml:22](https://github.com/rmems/corinth-canal/blob/main/github/workflows/gpu-tests.yml#L22)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*

## Python benchmark harness (`benchmarks/`)

A thin, dependency-light Python package (`corinth-canal-benchmarks` 0.2.0, `requires-python >= 3.11`, `dependencies = []`) holds the inference-backend adapters used to benchmark checkpoints: `ModelAdapter` (abstract), `MockModelAdapter`, `LlamaCppAdapter` (shells out to `llama-cli`, default 600 s timeout), `VllmAdapter`, and `HuggingFaceAdapter`. The runtimes are optional extras (`llama-cpp`, `vllm`, `huggingface`) imported lazily inside each adapter, so importing `benchmarks` is safe in CPU-only CI. CI runs `ruff check benchmarks` and `python -m unittest discover -s benchmarks/tests -v`; `just test` runs the same unit tests.

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `ee6bddf` (main)*
