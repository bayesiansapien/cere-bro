---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.10052
url: https://huggingface.co/papers/2612.10052
arxiv_url: https://arxiv.org/abs/2612.10052
date: 2026-12-10
---

# Training at Long Context via an Adaptive-Size Refreshable Memory

Memory in Transformers is passively retained: key-value pairs grow linearly with context, dominating peak memory and latency in training and inference. Human and chip memory, by contrast, survives only when actively refreshed. Existing methods either re-assess the whole memory at every step, which does not scale, or evict tokens regardless of future information. We propose Refreshable Memory (RefMem): every key-value pair is re-assessed against the latest query, per layer and head, each time it crosses a window boundary. This turns the KV cache into an adaptive-size recurrent state, with a policy learnt first by self-distillation and then from task rewards, under a penalty enforcing sub-linear memory growth. The same recurrence applies in training: sequences are processed chunk by chunk and the compressed memory is carried across them, while the gradient flows throughout the sequence. When Qwen3-4B-Thinking is post-trained by RLVR on prompts up to 160k tokens, RefMem's accuracy is statistically indistinguishable from that of full memory on six long-context benchmarks, whereas one-shot eviction (DMS) and compaction into text (inspired by MemAgent) are markedly inferior. At the same time, RefMem fits sim3times more context in a training step on an H200, and serves up to 6times more requests at once on SGLang, with 2.2times the throughput. Hence, RefMem holds promise for training on longer contexts with fewer accelerators.
