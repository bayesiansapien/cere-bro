---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10823
url: https://huggingface.co/papers/2612.10823
arxiv_url: https://arxiv.org/abs/2612.10823
date: 2026-12-08
---

# TinyLoop: Selective Block Looping Makes Parameter-Efficient DiTs

Diffusion Transformers (DiTs) have strong generative capabilities, but their large parameter counts limit deployment efficiency. Existing depth-pruning approaches reduce model size by removing redundant Transformer blocks directly, often at the cost of degraded generation quality. We propose TinyLoop, a parameter-efficient framework that combines structured depth pruning with selective, weight-shared reuse of retained blocks to recover computational depth. Our key observation is that retained blocks exhibit different sensitivities to repeated execution. To exploit this heterogeneity, TinyLoop learns per-block execution counts through compute-aware loop allocation. We then fine-tune the looped student with intermediate feature distillation from the pretrained teacher to recover generation quality. We evaluate TinyLoop on DiT and JiT for class-conditional image generation and on Qwen-Image for text-to-image generation. Experiments show that TinyLoop reduces the parameter count of DiT-XL/2 by 49.6%, with FID-50K increasing from 2.27 to 2.76 on ImageNet 256times256.
