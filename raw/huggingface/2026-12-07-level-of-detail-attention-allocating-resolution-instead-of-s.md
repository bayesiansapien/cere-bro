---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.043554+00:00
arxiv_id: 2612.06330
url: https://huggingface.co/papers/2612.06330
arxiv_url: https://arxiv.org/abs/2612.06330
date: 2026-12-07
---

# Level of Detail Attention: Allocating Resolution Instead of Sparsity

Most sparse attention methods attend to a subset of keys, ignoring the rest and thereby amplifying any mistakes while entirely removing the ignored set from softmax normalization. We introduce Level of Detail (LoD) Attention, a training-free approximation to dense softmax attention that represents less important keys and values at reduced resolution instead of discarding them. For language inference, LoD requires no changes to pretrained model weights and achieves O(N^{3/2}) prefill work and O(N^{1/2}) work per decode step. Experiments on Qwen3.8 and K2 Horizon show that LoD largely preserves aggregate quality. On Qwen3.8, two-tier LoD accelerates attention computation by over 6x during both prefill and decode in our 128K prompt batch size 8 benchmarks. Its similarity-based grouping scheme also permits the reduction of the LLM key-value cache to a compact INT4 representation, saving VRAM with little additional aggregate quality loss. To show the versatility of our method across modalities we also demonstrate LoD for MiniMax-H3 video generation. We release our code under the Apache 2 license at https://github.com/featherless-ai/LoD-paper
