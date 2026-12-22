---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.27680
url: https://huggingface.co/papers/2612.27680
arxiv_url: https://arxiv.org/abs/2612.27680
date: 2026-12-21
---

# TurboReflect: Infrastructure Optimization for Efficient Agentic Reflection

Agentic reflection improves the reliability of large language models (LLMs) by chaining generation, feedback, and refinement stages over a shared context, while multiplying their inference cost. However, efficient agentic reflection faces two coupled challenges: inference engines run each stage as an independent request, causing redundant prefill of the shared context, and accelerating redundant decoding under KV cache quantization incurs deployment-dependent verification time over this context that can cancel its gains. We propose TurboReflect, a training-free, model-agnostic system that accelerates each reflection program as one unit. For the first challenge, program-level context reuse resumes each later stage from its predecessor's KV cache in place, KV cache quantization fits more resident contexts, and locality-aware prefill-decode (P/D) disaggregation favors the instance that holds each stage's context, within a relative decode-latency budget δ. For the second, adaptive draft length sets draft lengths from verification times measured on the deployment. Evaluated on offline batches over an internal agentic benchmark, LongBench-Internal, across four models spanning latent, grouped-query, and hybrid attention, TurboReflect reduces cost by up to 3.1x and decode latency by up to 5.2x relative to vLLM, and reduces cost by up to 2.7x even when vLLM enables its native speculative decoding, KV cache quantization, and P/D disaggregation, while preserving overall task performance.
