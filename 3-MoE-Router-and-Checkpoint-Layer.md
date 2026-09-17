<!-- DeepWiki source=rmems/corinth-canal branch=main locale=en commit=8e11dd68 generated_at=2026-07-29T01:08:38.597886  refreshed_by=KAI (Muse) 2026-09-16 -->

# MoE Router and Checkpoint Layer

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/moe/adapter.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs)
- [src/moe/checkpoint.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/checkpoint.rs)
- [src/moe/mod.rs](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)

</details>



The Mixture-of-Experts (MoE) Router and Checkpoint Layer provides a unified interface for loading large-scale model checkpoints and executing expert selection logic. It acts as the bridge between the SNN-based projection system and the transformer-based routing weights found in production LLM checkpoints. The system supports multiple checkpoint formats (GGUF, Safetensors), various quantization schemes, and different simulation modes ranging from uniform stubs to full spiking membrane dynamics.

### System Context Diagram
This diagram illustrates how the `Router` bridges the high-level `ModelFamily` abstractions with the low-level `MappedGgufCheckpoint` and `MappedSafetensorsCheckpoint` entities.

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["MoE Model Family"]
        B["Checkpoint File"]
        C["Routing Mode"]
    end

    subgraph "Code Entity Space"
        A --> ModelFamily["ModelFamily (Enum)"]
        B --> CheckpointBackend["CheckpointBackend (Enum)"]
        C --> RoutingMode["RoutingMode (Enum)"]

        Router["Router (Struct)"]
        Router --> ModelAdapter["ModelAdapter (Struct)"]
        Router --> CheckpointBackend
        
        CheckpointBackend --> GGUF["CheckpointBackend::Gguf"]
        CheckpointBackend --> SF["CheckpointBackend::Safetensors"]
        
        ModelAdapter --> SynapseSource["SynapseSource (Enum)"]
    end

    Router -- "load_with_family_and_mode" --> ModelAdapter
    Router -- "forward" --> RouterOutput["RouterOutput (Struct)"]
```
**Sources:** [src/moe/mod.rs:101-104](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/moe/mod.rs:106-119](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/moe/adapter.rs:14-23](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs), [src/moe/mod.rs:122-134](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)

---

## Router API
The `Router` struct is the primary entry point for the MoE subsystem. It manages the lifecycle of a model checkpoint and provides the `forward` pass which maps input embeddings to expert weights.

- **Loading:** Use `load_with_family_and_mode` to initialize a router. It automatically probes the file type and resolves the appropriate `ModelAdapter` [src/moe/mod.rs:163-191](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs).
- **Routing Modes:** Supports `StubUniform` (static weights), `DenseSim` (standard softmax routing), and `SpikingSim` (LIF neuron dynamics applied to routing scores) [src/moe/mod.rs:41-41](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/types.rs:151-158](https://github.com/rmems/corinth-canal/blob/main/src/types.rs).
- **Outputs:** The `forward` method returns a `RouterOutput` containing `expert_weights`, `selected_experts` (top-k), and the `hidden` state [src/moe/mod.rs:137-141](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs).
- **Token Embeddings:** Provides `extract_token_embedding` to pull specific token vectors directly from the checkpoint's embedding matrix [src/moe/mod.rs:356-384](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs).

For details, see [Router API](3.1-Router-API).

**Sources:** [src/moe/mod.rs:106-119](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/moe/mod.rs:163-191](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/moe/mod.rs:137-141](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs)

---

## GGUF Checkpoint Parsing
The `MappedGgufCheckpoint` handles the complexities of the GGUF format, utilizing memory-mapping for efficient access to multi-gigabyte files without exhausting system RAM.

- **Memory Mapping:** Uses `memmap2` to create a copy-on-write mapping of the checkpoint [src/moe/gguf/map.rs:75-80](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/map.rs).
- **Dequantization:** Includes specialized pipelines for converting quantized rows (`Q8_0`, `Q5_K`, `Q6_K`, `IQ3_M`) into `f32` vectors for CPU-side routing [src/moe/checkpoint.rs:14-19](https://github.com/rmems/corinth-canal/blob/main/src/moe/checkpoint.rs).
- **CUDA Registration:** Supports `RegisteredCudaRegion` to pin host memory for direct GPU access [src/moe/gguf/cuda_register.rs:15-20](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/cuda_register.rs).
- **Format Specs:** Implements parsing for `GGUF_MAGIC`, `GGUF_VERSION`, and standard KV metadata types [src/moe/ggml.rs:5-32](https://github.com/rmems/corinth-canal/blob/main/src/moe/ggml.rs).

For details, see [GGUF Checkpoint Parsing](3.2-GGUF-Checkpoint-Parsing).

**Sources:** [src/moe/checkpoint.rs:14-19](https://github.com/rmems/corinth-canal/blob/main/src/moe/checkpoint.rs), [src/moe/gguf/map.rs:64-85](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/map.rs), [src/moe/ggml.rs:5-32](https://github.com/rmems/corinth-canal/blob/main/src/moe/ggml.rs)

---

## Model-Family Adapters
The `ModelAdapter` resolves the structural differences between various MoE architectures. It maps generic requests (e.g., "get routing weights") to specific tensor names like `ffn_gate_inp.weight`.

- **Supported Families:** Includes `Olmoe`, `Qwen3Moe`, `Gemma4`, `DeepSeek2`, `LlamaMoe`, `Zaya`, `Glm4`, and more [src/types.rs:125-149](https://github.com/rmems/corinth-canal/blob/main/src/types.rs).
- **Synapse Selection:** The `SynapseSource` logic determines if the system should use a `RoutingF32` tensor, a `DequantizedQ8_0` path, or a `SyntheticFallback` based on available tensors in the checkpoint [src/moe/adapter.rs:14-23](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs).
- **Metadata Inference:** Extracts `embedding_length`, `block_count`, and `expert_count` from GGUF KV pairs to populate the adapter [src/moe/adapter.rs:85-108](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs).

For details, see [Model-Family Adapters](3.3-Model-Family-Adapters).

**Sources:** [src/moe/adapter.rs:26-45](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs), [src/moe/adapter.rs:77-108](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs), [src/moe/adapter.rs:14-23](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs)

---

## Safetensors Inspection
While GGUF is the primary runtime format, `MappedSafetensorsCheckpoint` provides compatibility with HuggingFace-style Safetensors.

- **Header Inspection:** Can parse the JSON header of a Safetensors file to generate a manifest without loading the full tensor payload [src/moe/safetensors/mod.rs:54-65](https://github.com/rmems/corinth-canal/blob/main/src/moe/safetensors/mod.rs).
- **Routing Integration:** `safetensors_gate_scores` provides the mathematical bridge to use Safetensors-backed weights in the standard routing pipeline [src/moe/routing.rs:88-106](https://github.com/rmems/corinth-canal/blob/main/src/moe/routing.rs).
- **Adapter Resolution:** `resolve_safetensors_adapter` handles family detection and tensor mapping specifically for Safetensors layouts [src/moe/adapter.rs:361-417](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs).

For details, see [Safetensors Inspection](3.4-Safetensors-Inspection).

**Sources:** [src/moe/mod.rs:103-103](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/moe/routing.rs:88-106](https://github.com/rmems/corinth-canal/blob/main/src/moe/routing.rs), [src/moe/adapter.rs:361-417](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs)

---

## Checkpoint Loading Flow
This diagram traces the data flow from a raw file path to a fully initialized `Router`.

```mermaid
sequenceDiagram
    participant U as User/Caller
    participant R as Router::load
    participant C as checkpoint::probe_and_map
    participant A as adapter::resolve_adapter
    participant G as MappedGgufCheckpoint

    U->>R: load_with_family_and_mode(path, ...)
    R->>C: probe_and_map_checkpoint(path, ...)
    C->>G: new (mmap file)
    G-->>C: MappedGgufCheckpoint
    C-->>R: (RouterMetadata, CheckpointBackend, ModelAdapter)
    R->>A: resolve_adapter(Metadata, Checkpoint)
    A-->>R: ModelAdapter (tensor names)
    R-->>U: Router { loaded: true }
```
**Sources:** [src/moe/mod.rs:193-205](https://github.com/rmems/corinth-canal/blob/main/src/moe/mod.rs), [src/moe/gguf/map.rs:64-85](https://github.com/rmems/corinth-canal/blob/main/src/moe/gguf/map.rs), [src/moe/adapter.rs:77-82](https://github.com/rmems/corinth-canal/blob/main/src/moe/adapter.rs)

---

*Last updated: 2026-09-16*
*Updated by: KAI (Muse) — wiki refresh 2026-09-16*
*Sources: Devin DeepWiki (`rmems/corinth-canal` @ `8e11dd68`, generated 2026-07-29T01:08:38.597886) · package tip `b5acf60` (main @ 0.2.0)*
*DeepWiki: https://app.devin.ai/wiki/rmems/corinth-canal?branch=main*
