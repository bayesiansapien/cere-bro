---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.38485
url: https://huggingface.co/papers/2611.38485
arxiv_url: https://arxiv.org/abs/2611.38485
date: 2026-12-02
---

# Representation-Augmented Diffusions

Diffusion models achieve state-of-the-art sample quality but lack an inherent mechanism to learn explicit semantic representations of the data. We propose Representation-Augmented Diffusions (RAD), a new class of diffusion models that augments the denoising process with semantic representations as latent variables. We derive a variational lower bound for this model that recovers existing representation alignment methods as special cases and motivates a practical training objective. Our framework reveals a simple design choice that existing representation alignment methods leave unused: feeding the aligned representation back into the denoiser. This idea leads to order-of-magnitude reductions in the training iterations and sampling steps needed to reach a given sample quality, along with improved data efficiency, over standard diffusion. For instance, on class-conditional ImageNet 256x256 without classifier-free guidance, RAD matches the FID of SiT (trained for 7M iterations) with 70x fewer training iterations while preserving discriminative properties, demonstrating that strong representations can be learned without compromising sample quality. Across model scales, RAD outperforms or performs comparably to state-of-the-art representation alignment methods. RAD is also particularly effective with few sampling steps, and transfers to text-conditioned image generation. Overall, RAD is a strong alternative for efficient diffusion model training. Our code and models are available at https://github.com/mandt-lab/RAD
