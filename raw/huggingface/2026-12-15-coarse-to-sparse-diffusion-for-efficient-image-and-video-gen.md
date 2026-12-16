---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.10446
url: https://huggingface.co/papers/2612.10446
arxiv_url: https://arxiv.org/abs/2612.10446
date: 2026-12-15
---

# Coarse-to-Sparse Diffusion for Efficient Image and Video Generation

Diffusion models have been widely used for visual content generation, but self-attention in diffusion transformers scales quadratically with the number of generated tokens, making it substantially more costly to scale to higher resolutions and longer videos. The power-law spectra of images and videos suggest that diffusion models resolve coarse low-frequency structure early in denoising, with attention increasingly localized as high-frequency details emerge. We propose Coarse-to-Sparse (C2S) Diffusion, a principled framework that accelerates diffusion models by progressively increasing resolution and localizing attention during denoising. To this end, we use the model's power spectrum to determine spatiotemporal coarse and sparse schedules with only two hyperparameters. C2S accelerates pre-trained diffusion models training-free by up to 12.8x on images, 7.6x on videos, and 86.6x with few-step distillation, generating faster than one base-model denoising step while maintaining high generation quality. It also accelerates world-action models while maintaining success rate, improves quality and efficiency with post-training, and supports pre-training with an order of magnitude less compute.
