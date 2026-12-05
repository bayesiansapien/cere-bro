---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.04334
url: https://huggingface.co/papers/2612.04334
arxiv_url: https://arxiv.org/abs/2612.04334
date: 2026-12-04
---

# Native Autoregressive Few-step Video Diffusion Model

We study whether we can train a native autoregressive video generation model without bidirectional pretraining. Video is a causal visual representation for temporal evolution, yet the common practice of training autoregressive video generators starts from a bidirectional pretrained model, requiring an additional ODE-init stage to bridge the gap between bidirectional and AR models, yielding suboptimal performance. Our method introduces (1) multi-step autoregressive video pretraining with an independent KV writer and Decoupled Muon optimizer for faster convergence and better performance; and (2) Causal Score Distillation (CSD) that removes the need for a bidirectional score model in few-step distillation. For image-to-video generation on UCF-101, our NAR consistently outperforms the bidirectional model by 21.5% and bidirectional-teacher-forcing training by 24.2% in FVD. Evaluated on VBench text-to-video generation, our NAR outperforms Wan2.1-1.3B and MAGI-1-4.5B, and is comparable to Causal Forcing. To the best of our knowledge, we present the first complete native autoregressive video pipeline from pretraining to few-step distillation, achieving high-quality, few-step video generators.
