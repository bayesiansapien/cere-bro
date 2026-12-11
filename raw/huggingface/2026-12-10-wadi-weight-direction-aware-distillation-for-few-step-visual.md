---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.12549
url: https://huggingface.co/papers/2612.12549
arxiv_url: https://arxiv.org/abs/2612.12549
date: 2026-12-10
---

# WaDi: Weight Direction-aware Distillation for Few-step Visual Generation

Despite the impressive performance of diffusion models in image and video generation, their slow inference limits practical deployment. Recent works accelerate inference by distilling multi-step diffusion into one- or few-step generators. To better understand the distillation mechanism, we analyze U-Net/DiT weight changes between one-step image generators and their multi-step teacher counterparts. Our analysis reveals that changes in weight direction far exceed those in weight norm and exhibit a low-rank structure, suggesting that direction is a key factor in distillation. We further observe similar direction-dominated weight changes in few-step video distillation. Motivated by this insight, we propose the Low-rank Rotation of weight Direction (LoRaD), a parameter-efficient adapter tailored to diffusion distillation. LoRaD models these structured directional changes with learnable rotations whose angle matrix is factorized into two low-rank matrices. We further integrate LoRaD into Variational Score Distillation (VSD), resulting in Weight Direction-aware Distillation (WaDi), a parameter-efficient diffusion distillation framework. For one-step image generation, WaDi achieves state-of-the-art (SOTA) FID scores on COCO 2014 and COCO 2017 while training only about 10% of the U-Net/DiT parameters. Furthermore, the distilled model also plugs into downstream pipelines such as ControlNet. For four-step video generation, WaDi achieves SOTA VBench Total Scores in both bidirectional and causal settings on Wan2.1 while training only about 20% of the DiT parameters. WaDi further scales to the 33B MiniMax-H3 audio-video model, achieving the highest Total Score on VideoGen-Eval. Code is available at https://github.com/gudaochangsheng/WaDi.
