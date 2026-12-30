---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.42892
url: https://huggingface.co/papers/2612.42892
arxiv_url: https://arxiv.org/abs/2612.42892
date: 2026-12-29
---

# HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction

Video diffusion models synthesize complex and visually-compelling dynamical scenes, but extending their capabilities beyond pixels requires generating explicit motion that faithfully matches the video. Such co-generation could power animation engines and provide structured demonstrations for embodied AI. In particular, generation of dexterous manipulations could resolve the data scarcity problem in Human-Object Interaction (HOI), yet the alignment between generated actions and their visual appearance remains challenging. To this end, we introduce HOIDirector, a framework that learns a joint representation of videos, 3D hand motion, and 2D trajectories of manipulated objects within a pretrained video diffusion transformer. These complementary modalities describe the visual context, hand articulation, and visible effects of an interaction. To learn their correspondences, we introduce a dedicated cross-modal attention head that associates hand and object tokens with their corresponding video regions. We further introduce conditional RoPE biasing, and augment action tokens with positional encodings of corresponding video patches. Together, these mechanisms encourage cross-modal alignment during joint and conditional generation. Experiments show that HOIDirector reliably generates all three modalities, outperforms evaluated baselines in both conditional and joint generation, and achieves the best alignment between videos and 3D hand motion. Code and models will be open-sourced.
