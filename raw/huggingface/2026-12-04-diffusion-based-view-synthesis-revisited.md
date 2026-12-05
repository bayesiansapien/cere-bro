---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.06207
url: https://huggingface.co/papers/2612.06207
arxiv_url: https://arxiv.org/abs/2612.06207
date: 2026-12-04
---

# Diffusion-Based View Synthesis Revisited

Pretrained video diffusion models offer strong priors for novel view synthesis (NVS), yet existing adaptations either depend on explicit 3D geometry or apply invasive conditioning that alters the backbone's native representations. In this work, we revisit how video diffusion models are adapted for NVS, guided by one principle: preserve what the frozen backbone already does well and train only what it lacks. Probing a frozen video model, we find that it can already transfer content from a reference view to a target view; what it lacks is precise camera control. We further analyze camera control fidelity across existing conditioning paradigms and introduce an architecture that accurately routes conditioning signals to their target frames. This design lets a single model handle both sparse-view and continuous-trajectory NVS, closing a longstanding divide between the two. Combining this architecture with carefully designed training and data recipes, our model, ViewNeXt, achieves the best perceptual quality across a wide range of benchmarks and more accurate camera control than geometry-conditioned methods. Remarkably, the entire training curriculum takes only 650 GPU hours, further substantiating our principle.
