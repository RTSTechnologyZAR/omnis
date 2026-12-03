# System requirements

These are **provisional release recommendations**, not measured hard minimums. They assume chat/coding with a quantized 7B model and moderate context. Model size, context, parallel applications and optional features affect memory use.

| Component | Practical starting point | Recommended chat/coding setup |
| --- | --- | --- |
| Operating system | Windows 11 x64 | Windows 11 x64 |
| Processor | Modern 4-core x64 processor with AVX2 | Modern 6–8-core x64 processor with AVX2 |
| System RAM | 16 GB | 32 GB |
| Graphics | CPU-only model operation is possible; a compatible 4 GB GPU can assist with partial offloading | Compatible GPU with 8–12 GB VRAM |
| Storage | SSD; plan for approximately 30 GB free initially | NVMe SSD; approximately 50–100 GB free |
| Model | One small quantized model, modest context | Quantized 7B model with more memory/context headroom |

Storage numbers are planning allowances pending installed-size measurement. Additional model weights, caches, generated assets and 3D environments need extra space. CPU-only operation is generally slower than an appropriate GPU configuration.

[LM Studio's Windows requirements](https://lmstudio.ai/docs/app/system-requirements) specify AVX2 on x64 and recommend at least 16 GB RAM and 4 GB dedicated VRAM. Its [model-loading options](https://lmstudio.ai/docs/cli/local-models/load) support adjusting GPU offload and estimating memory use.

## Larger coding models

For a 30B Q4 coding model, a practical higher-memory recommendation is **64 GB RAM**, with **24 GB VRAM** preferable for greater GPU offload. This is guidance, not a requirement that every 30B model must use that combination. Partial offloading and different quantizations change the tradeoffs.

For scale, the [ggml-org Qwen3-Coder-30B Q4_K_M model file](https://huggingface.co/ggml-org/Qwen3-Coder-30B-A3B-Instruct-GGUF/tree/main) is approximately 18 GB before context/runtime overhead.

## Experimental 3D backend

Omnis's Windows interface connects to an external 3D environment. That environment's operating system, GPU, model and toolchain requirements must be checked independently.

| Upstream backend | Published GPU baseline | Upstream test scope |
| --- | --- | --- |
| [Original TRELLIS](https://github.com/microsoft/TRELLIS) | NVIDIA GPU with at least 16 GB memory | Primarily Linux-tested; Windows guidance is not fully tested upstream |
| [TRELLIS.2](https://huggingface.co/microsoft/TRELLIS.2-4B) | NVIDIA GPU with at least 24 GB memory | Linux-tested upstream |

Customized Windows/Intel paths used during Omnis development are experimental. These upstream specifications do not certify Omnis's installed 3D workflow or establish full feature parity across backends.

Review [3D limitations](KNOWN_ISSUES.md#3d-modeling-and-asset-generation--experimental) and [optional dependencies](DEPENDENCIES.md) before configuring generation.
