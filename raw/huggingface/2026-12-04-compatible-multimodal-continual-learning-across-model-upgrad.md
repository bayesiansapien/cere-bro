---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05233
url: https://huggingface.co/papers/2612.05233
arxiv_url: https://arxiv.org/abs/2612.05233
date: 2026-12-04
---

# Compatible Multimodal Continual Learning Across Model Upgrades

Continual learning systems are built to last, but their base models are not. As Multimodal Large Language Models improve, deployed systems must transfer acquired capabilities to new models without original task data. We introduce a new Continual Learning (CL) setting in which the base model is replaced mid-stream without past task data, and learning resumes. A successful upgrade achieves a compatible replacement: retaining acquired skills, improving general abilities over the old system, and outperforming the unadapted new model on prior tasks. Transferring knowledge at replacement time risks propagating the forgetting accumulated by the old model. To address this, we propose CoBe, which captures behavior when each task is learned, before it can be forgotten. After every task, CoBe writes a task bequest of web-retrieved images, generated questions, and model answers, storing no original examples. At replacement, training on bequests requires neither the retired model nor architectural correspondence. Across 72 configurations (three benchmarks, eight model upgrades, three CL methods), CoBe achieves 38 compatible replacements (vs. at most 10 for baselines) and outperforms the old system in 61 cases.
