---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.41484
url: https://huggingface.co/papers/2612.41484
arxiv_url: https://arxiv.org/abs/2612.41484
date: 2026-12-29
---

# DEYES: Denoise Everything You Ever Saw: Pretrained Visual Priors for Spatiotemporal Monte Carlo Denoising

Physically based rendering produces much of the synthetic data that vision models train on, and Monte Carlo sampling sets its cost. A denoiser must reconstruct unbounded linear HDR radiance corrupted by heavy-tailed noise, a problem unlike photographic restoration. We ask whether visual representations learned from photographs transfer to Monte Carlo denoising. DEYES reads the features of a pretrained DINOv3 ConvNeXt encoder out as a multi-scale kernel pyramid that filters linear radiance with non-negative weights. Fine-tuned only on the open Noisebase corpus, it beats OIDN 2.5 and OptiX 9.1 on PSNR at every sample count from 1 to 512 on 39 scenes from an unseen renderer (Mitsuba 3), and beats OIDN, OptiX and NPPD on all temporal metrics on Noisebase video. Fine-tuned for 7,500 steps (about 8.9 A40-hours), it already beats the best of OIDN, OptiX and NPPD on PSNR and L1 at every sample count on Mitsuba, NB-warm and NB-cold. With one eighth of the training data, DEYES beats all baselines on mean PSNR on the same three sets. Controls credit much of the gain to the prior: at equal training steps, fine-tuning from DINOv3 beats training from scratch on every evaluation set. A ConvNeXt pretrained by masked reconstruction on ImageNet-1k recovers nearly all of DINOv3's gain, while DINOv3's weights with their structure shuffled recover none of it. What transfers is therefore a generic pretrained visual prior, not something specific to DINOv3. Measured end to end over the 39 Mitsuba scenes, DEYES saves over half of the total render-plus-denoise time needed to reach the best baseline's L1 and LPIPS (50-81%), and 31-45% to reach its PSNR, over a wide range of quality targets. Deployed in INT8, two variants run at about 5 and 18 frames per second at 1920x1024 on one A40. Project page: https://deyes-denoise.pages.dev.
