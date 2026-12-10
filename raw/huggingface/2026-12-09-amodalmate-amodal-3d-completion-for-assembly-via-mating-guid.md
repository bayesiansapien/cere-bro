---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.10420
url: https://huggingface.co/papers/2612.10420
arxiv_url: https://arxiv.org/abs/2612.10420
date: 2026-12-09
---

# AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair

Amodal 3D completion aims to recover the complete 3D geometry of a partially occluded object from a single image. For parts in an assembly, visual plausibility alone is insufficient: when the hidden region contains the mating interface, even small geometric errors can prevent two parts from fitting together. We formulate amodal 3D completion for assembly, where the completed part must both match the visible evidence and fit a mating part whose complete 3D geometry is given. We propose AmodalMate, an agentic framework that uses the mating part to recover the hidden interface rather than relying solely on generic shape priors. It first generates a 3D candidate with pretrained 2D amodal completion and image-to-3D models. AmodalMate then performs mating-guided interface repair by diagnosing the candidate against the mating part, deciding whether to create, reshape, or reposition the interface, or to correct the upstream stage that introduced the error, implementing the repair as a geometry program, and verifying the fit by trial assembly. To avoid solving recurring defects from scratch, it distills verified repair programs into a reusable skill library and adapts them to new parts without updating model weights. We further construct a benchmark of mechanical part pairs with partially to completely occluded mating interfaces. Experiments show that AmodalMate substantially improves both reconstruction quality and assembly success over pipelines that combine existing amodal 3D completion and assembly methods, while nearly eliminating interpenetration between the assembled parts. Project page: https://huanngzhe.github.io/AmodalMate/.
