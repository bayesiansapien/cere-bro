---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14481
url: https://huggingface.co/papers/2612.14481
arxiv_url: https://arxiv.org/abs/2612.14481
date: 2026-12-10
---

# Text-to-Image Diffusion Distillation with Conditional Attraction and Marginal Repulsion

Few-step text-to-image generation can be achieved by distilling a pretrained diffusion model with Distribution Matching Distillation (DMD), or by training a generator directly on data with drifting models. These methods impose distinct training requirements: DMD incurs substantial overhead from training an auxiliary diffusion model, whereas drifting models require large sets of generated samples for each condition to estimate the drifting field. Both limitations arise from estimating the evolving conditional generator distribution. To address this issue, we propose Conditional Attraction and Marginal Repulsion (CAMR), a framework that preserves conditional attraction while defining repulsion against the marginal reference. CAMR combines a teacher-derived field formed from the conditional-unconditional score difference with a sample-derived field that repels from the evolving generator marginal, approximated using a queue shared across conditions. This formulation removes the need for auxiliary score estimation and large sample sets for each condition. Experiments on three Stable Diffusion 3 backbones demonstrate that CAMR achieves superior generation quality while reducing training time by approximately 80% compared to DMD2. Project page: https://zju-pi.github.io/diff-distiller/camr/.
