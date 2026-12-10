---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.12225
url: https://huggingface.co/papers/2612.12225
arxiv_url: https://arxiv.org/abs/2612.12225
date: 2026-12-09
---

# DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer

Despite recent progress in on-device image generation, supporting diverse generation and editing tasks while maintaining high visual quality remains challenging. We introduce DreamLite2, a compact Diffusion Transformer (DiT) that unifies text-to-image generation with instruction-guided single- and multi-image editing on mobile devices. DreamLite2 features a 0.39B-parameter hybrid DiT backbone that combines linear and full attention to balance computational efficiency and visual modeling capacity. A lightweight module further downsamples VAE latents to reduce per-step computation, yielding an overall spatial downsampling factor of 32times relative to the input image. For training, we first adopt progressive omni pretraining followed by supervised fine-tuning to establish complementary generation and editing capabilities. Task-specific post-training then refines a generation expert through on-policy distillation (OPD) from a strong server-side teacher and an editing expert through reinforcement learning. Their complementary capabilities are consolidated into a unified compact model through task-routed multi-teacher OPD. Finally, a two-stage step-distillation pipeline enables four-step, 1024 times 1024 image generation and editing in under 3 seconds on an iPhone 17 Pro. Experiments show that DreamLite2 outperforms existing on-device models, delivering high-quality, versatile image generation and editing under mobile resource constraints.
