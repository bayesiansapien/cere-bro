---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.40750
url: https://huggingface.co/papers/2612.40750
arxiv_url: https://arxiv.org/abs/2612.40750
date: 2026-12-28
---

# UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs

Visual generative models rely on incompatible VAEs, trapping decoders, super-resolvers, editors, and diffusion transformers in single-tokenizer silos. We present UniLatent, a canonical-space O(N) latent hub enabling pixel-free interoperability across 13 2D and 3D VAEs without non-anchor pairs. Unseen tokenizers onboard to one canonical space U from anchor tuples via analytic phase cores, symmetric grafting, and offline spectral pullback. Folding per-codec LoRA into one frozen backbone cuts backbone storage 3.14times (and nearly halves small standalone copies at compact rank) at zero merged overhead. Two-hop routing matches full-budget pairwise bridges on unseen video and leads editing by +7.59 dB. It speeds video up to 4.12times on NPU (and across all 3D routes on A800) with native compositing.
