---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.09618
url: https://huggingface.co/papers/2612.09618
arxiv_url: https://arxiv.org/abs/2612.09618
date: 2026-12-11
---

# Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors

Multi-agent video world models generate future observations for agents moving through a shared environment. A central challenge is maintaining scene consistency across agents, especially when generating regions not visible in their initial frames. Existing approaches share information across agents but leave spatial correspondences between their video tokens largely implicit. We propose a multi-agent video world model with 3D Anchor Attention, which uses shared 3D anchors to guide information exchange across agents according to scene geometry. These anchors gather features from video tokens and share them across agents for consistent scene generation. We sample anchors along target camera rays and refine uncertain anchor depths along each ray during generation, aligning anchors with scene surfaces to connect video tokens corresponding to the same scene locations across agents. We collect two-agent video datasets for static and dynamic scenes and introduce SharedScene-Bench for evaluating cross-agent scene consistency. Experiments show that our model outperforms prior multi-agent video world models in scene consistency across both static and dynamic scenes, while achieving superior visual quality in static scenes.
