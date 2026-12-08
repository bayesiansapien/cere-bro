---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.048406+00:00
arxiv_id: 2611.39249
url: https://huggingface.co/papers/2611.39249
arxiv_url: https://arxiv.org/abs/2611.39249
date: 2026-12-07
---

# Unlocking Hidden Skills of Generalist Robot Policies by Steering Them in the Right Direction

Generalist robot policies learn manipulation skills across many scenes, but can repeatedly produce the wrong motion when a task requires reaching a different object or destination. Often the policy can produce the needed motion but does not choose it. Steering adjusts a policy toward a desired outcome at test time, interactively or autonomously, but earlier methods act on the initial noise of the policy's sampler and struggle to change the action distribution sufficiently. We show that a correct action that is unlikely in the policy's distribution is reached from the noise only by a rare sample, while a small push at every denoising step reaches it directly. We introduce Contrastive Direction Steering (CDS), an unsupervised method that learns reusable steering directions in the flow matching space from existing training data, without labels or weight updates. Each direction is an offset to the policy's action representations that changes its predictions consistently across scenes. At inference, a target position from a person or a vision-language model determines which directions are applied. Across vision-language-action policies and world action models, CDS achieves 3.7 to 7.8 times the base-policy success rate on held-out LIBERO tasks, improves task success by 25% relative on RoboLab-120, and raises the score on a real Franka arm from 32% to 79%.
