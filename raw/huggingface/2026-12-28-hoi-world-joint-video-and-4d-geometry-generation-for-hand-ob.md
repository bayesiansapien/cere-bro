---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.40471
url: https://huggingface.co/papers/2612.40471
arxiv_url: https://arxiv.org/abs/2612.40471
date: 2026-12-28
---

# HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction

Forecasting hand-object interaction (HOI) in 4D is challenging because severe occlusion and limited HOI annotations make it difficult to learn broad interaction priors from task-specific datasets alone. Meanwhile, large-scale video generation models encode rich semantic and motion regularities, but these priors are not directly accessible for geometry-aware HOI reasoning due to a representation gap between 2D video latents and explicit 3D interaction states. We present HOI-World, which bridges this gap by extending a pretrained latent video diffusion model with a point-cloud latent branch and denoising video and geometry together in a unified latent space. We represent geometry as canonicalized 4D point clouds in which every point carries its current position, its position in the first frame, and a hand/object identity marker, enabling joint prediction of future RGB videos and aligned geometric states with built-in temporal correspondence. A lightweight post-processing stage further recovers structured interaction parameters, including rigid object motion and MANO hand parameters. Extensive experiments show that HOI-World improves contact consistency and reduces interpenetration over prior HOI motion generators. Starting from the same first frame, different prompts lead to different futures in both video and 3D.
