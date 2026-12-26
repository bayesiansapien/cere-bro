---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.30876
url: https://huggingface.co/papers/2612.30876
arxiv_url: https://arxiv.org/abs/2612.30876
date: 2026-12-25
---

# SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency

Previous spatial understanding approaches typically rely on vision-language models (VLMs) to generate spatial answers either directly from video or with the aid of geometric features and tools. However, we observe that these methods often give different answers to semantically equivalent questions about the same scene, revealing an inconsistency between their predictions and the geometry of the referenced objects that is a key bottleneck for their performance. In this paper, we propose SpaceNeXt, a new framework that explicitly establishes language-geometry consistency by identifying each referenced instance and lifting its observations into a shared 3D space. We show that this strategy can unify diverse spatial tasks by focusing the VLM on instance identification for geometric computation instead of learning task-specific answer mappings or tool-use policies. With a frozen 27B VLM, SpaceNeXt achieves an average score of 85.9 on ReVSI-1K, outperforming GPT-6-Astra and the evaluated spatial agents. Trained on only 17K examples, SpaceNeXt-4B achieves 76.5 on full ReVSI and 86.5 on VSTI-Bench, surpassing the strongest open-source baseline on both. It also outperforms evaluated baselines on OST-Bench, OVO-S-Bench, and OSI-Bench.
