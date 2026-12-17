---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.20844
url: https://huggingface.co/papers/2612.20844
arxiv_url: https://arxiv.org/abs/2612.20844
date: 2026-12-16
---

# Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling

Long-context reasoning must keep persistent facts accessible while discarding overwritten states and closed drafts. Yet append-only attention grows memory linearly, fixed-size recurrences hit a strict rank ceiling, and decaying attention variants weaken persistent facts. We present Delta-Softmax Attention, equipping full attention with key-selective erasure via a thresholded cosine kernel. Its interference-free erasure capacity scales exponentially with dimension while co-aged persistent facts have zero decay. Page-aligned kernels and Survival-Time RoPE convert soft decay during parallel training into physical page removal at inference, unlocking 0.0 B/tok 3{:}1 hybrids and doubling the asymptotic log-slope of test-time compute scaling. Delta-Softmax solves 8times super-rank overwriting and removes outdated pages at zero perplexity gap in native pretraining. For frozen models, Zero-LoRA self-distillation and Reinforcement Learning for Selective Erasure (RLSE) adapt Qwen3.5-9B with 0.38% added parameters, outperforming full memory on LongBench v2 (54.87% vs.\ 53.28% in 2048 MB) and compressing 262K-token state by 12.0times to 689 MB at 0.0 B/tok.
