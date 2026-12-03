---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.40556
url: https://huggingface.co/papers/2611.40556
arxiv_url: https://arxiv.org/abs/2611.40556
date: 2026-12-02
---

# DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes

Novel-view synthesis (NVS) empowers realistic simulation along alternative camera trajectories in autonomous driving. However, 3DGS approaches continue to struggle with per-scene parameter estimation and restricted visibility under large viewpoint variations. While video diffusion priors offer a promising alternative, the iterative denoising incurs substantial computational costs, and autoregressive generation can lead to accumulating appearance drift over long sequences. In this paper, we present DriveRender, a geometry-grounded generative rendering framework for efficient and continuous driving NVS. Our core insight is that explicit geometric conditioning from point-cloud projections strictly constrains scene structure, allowing aggressive denoising step reduction without sacrificing fidelity. Built upon a coverage-aware warping strategy and a staged distillation pipeline, our framework preserves long-horizon temporal coherence with minimal inference steps. Extensive experiments on diverse driving datasets demonstrate that DriveRender achieves high-quality, temporally consistent novel-trajectory synthesis in only 1--4 denoising steps, unlocking efficient data generation for autonomous driving simulation.
