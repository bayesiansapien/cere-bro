---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.14252
url: https://huggingface.co/papers/2612.14252
arxiv_url: https://arxiv.org/abs/2612.14252
date: 2026-12-16
---

# Follow the BEEP: Belief over Entities for Embodied Spatial Perception

We introduce BEEP (Belief over Entities for Embodied Spatial Perception), a spatial model that predicts the state of a scene as a belief over its entities directly from RGB views. Given a query that specifies sets of objects, rooms or cameras, BEEP estimates metric 3D attribute distributions of every matching entity, such as the position, size and orientation of an object, including entities that the views show only in part or not at all. A frozen vision-language model (VLM) agent uses this belief as its single interface for spatial reasoning and active exploration, and the distribution spreads quantify estimation uncertainty, telling it where to look and when to stop. Trained on 3D annotations alone, BEEP leads twelve of thirteen benchmarks of passive spatial question answering, 3D grounding from unposed RGB, and active embodied question answering and goal navigation, including our new BEEP-Bench, and improves on the best prior method by 8.1 points on ReVSI, 5.5 on Multi3DRefer and 24.9 on BEEP-Bench.
