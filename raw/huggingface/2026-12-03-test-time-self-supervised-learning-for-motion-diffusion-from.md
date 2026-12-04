---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.130774+00:00
arxiv_id: 2612.03722
url: https://huggingface.co/papers/2612.03722
arxiv_url: https://arxiv.org/abs/2612.03722
date: 2026-12-03
---

# Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos

Occlusions in monocular video leave 3D human motion underconstrained, even when pretrained diffusion models provide plausible completions. A limb hidden in one interval may be reliably visible elsewhere in the same video. We propose a test-time training (TTT) framework for motion diffusion that turns these observations into a self-supervised recovery objective. We mask the limb in RGB frames where it is reliably visible and use 2D locations estimated before masking to supervise its projected reconstruction from the remaining evidence. The recovery loss updates video-specific low-rank fast weights in the motion denoiser while keeping its pretrained parameters frozen, after which the updated model reconstructs the original video. During training, second-order meta-learning fits a shared update basis using paired 3D motion to supervise reconstruction after the self-supervised updates. Compared with their frozen baselines, DuoMo and GENMO with test-time updates achieve lower mean vertex error in masked regions on BEDLAM and higher pose accuracy in EMDB-1 windows with known cameras.
