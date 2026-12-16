---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.03282
url: https://huggingface.co/papers/2612.03282
arxiv_url: https://arxiv.org/abs/2612.03282
date: 2026-12-15
---

# Harnessing Intact Semantic Representation for Discrete Visual Generation

Discrete diffusion for visual generation offers a promising path toward unified multimodal modeling through its compatibility with language models and efficient parallel sampling. However, its image generation quality still lags behind continuous diffusion models. Recent advances in continuous diffusion have leveraged semantic priors from pretrained visual encoders to improve generation quality, yet their potential remains underexploited in discrete diffusion. In this paper, we propose Intact Semantic Representation-Guided Discrete Diffusion (IRD), a framework that jointly generates semantic representations and reconstruction-oriented image latents, leveraging high-level semantic guidance while preserving low-level image details. We observe that vanilla joint modeling can predict meaningful semantic information even at early denoising stages, yet progressive unmasking in discrete diffusion retains only a subset of predicted tokens, preventing complete semantic information from being carried forward and hindering generation quality. To overcome the limitation of incomplete propagation, we introduce a dedicated self-conditioning mechanism, which reuses previous-step uncommitted predictions to provide intact semantic guidance throughout the denoising process. Experiments on class-conditional ImageNet 256x256 demonstrate that IRD achieves a state-of-the-art FID of 1.17 among discrete diffusion methods, delivering generation quality comparable to leading continuous diffusion models. Code will be publicly available at https://github.com/yuemingPAN/IRD.
