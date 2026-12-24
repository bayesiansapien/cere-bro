---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.18237
url: https://huggingface.co/papers/2612.18237
arxiv_url: https://arxiv.org/abs/2612.18237
date: 2026-12-23
---

# SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation

Object-goal navigation (ObjectNav) requires an agent to find a target object in an unknown environment. Existing zero-shot methods primarily guide exploration toward unexplored areas, while viewpoint optimization is typically applied only after a target candidate has been detected. Consequently, a target requiring fine-grained observation can be missed even though its surrounding area has been traversed, and existing methods do not bring the search back to recover it. To address this limitation, we propose SAFARI, a zero-shot ObjectNav framework for target-adaptive search over functional regions. SAFARI incrementally groups nearby objects that support a shared function into functional regions, yielding a compact representation of local functional context. We further introduce a VLM-guided adaptive search policy with Region-Frontier Reasoning, which masks frontiers associated with regions where the target is unlikely to appear and selects objects in target-relevant regions for re-observation from a closer viewpoint. We evaluate SAFARI on HM3D-OVON, HM3D-v1, and HM3D-v2, where it achieves the highest SPL across all three benchmarks and the best or second-best SR among compared zero-shot methods. Ablation studies further validate the effectiveness of functional region construction and the complementary roles of frontier masking and object-guided re-observation.
