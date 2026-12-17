---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.18018
url: https://huggingface.co/papers/2612.18018
arxiv_url: https://arxiv.org/abs/2612.18018
date: 2026-12-16
---

# No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference

Efficient inference is essential to both developing and deploying large language models (LLMs). However, existing inference engines rely on model-specific implementations that struggle to keep pace with rapidly evolving model architectures, leaving many models without efficient inference support even when their definitions and trained weights are available. This calls for ad hoc inference: the ability to run efficient inference on demand without developing a dedicated inference implementation for each model.
  We present InferGen, a compiler and runtime for model-agnostic ad hoc inference. By analyzing operator semantics and dependencies, InferGen automatically transforms the forward computation used for training into incremental execution, derives state management semantics, and lowers the resulting program to existing inference engines including vLLM, SGLang, and HuggingFace Transformers, as well as a standalone native runtime. InferGen requires no modifications to the original model implementation. Across nine diverse models, InferGen generates efficient inference implementations in under 30 seconds. For models without native engine support, InferGen improves throughput by up to 789.1x over compiled full-prefix execution. For models already supported by vLLM, InferGen achieves 1.00x native vLLM throughput on geometric average; the same compiled plans also transfer to SGLang and Transformers, tracking native Qwen3-8B within 1% and reaching 1.09x-1.18x native SGLang throughput on hybrid LFM2-2.6B.
