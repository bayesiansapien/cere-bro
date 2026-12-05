---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.02599
url: https://huggingface.co/papers/2612.02599
arxiv_url: https://arxiv.org/abs/2612.02599
date: 2026-12-04
---

# ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments

Reconstructing an outdoor driving scene requires assembling partially observed buildings, vehicles, and street objects into a coherent 3D world. We propose ARC3D, in which an LLM agent reconstructs such scenes from multi-view video and LiDAR as scene models that are complete, with geometry extending beyond the visible surfaces, and decomposable into separate object instances. Our key contribution is an agentic harness (i.e. a controller) that runs an LLM agent in a build-audit-fix loop, using a toolkit of predefined tools and a parametric scene representation, in which each object is described by a specification: a short list of values that determine its shape and placement. To build the scene, the agent measures each object with these tools (e.g. a vehicle's height from LiDAR) and writes the values into its specification, which a deterministic builder converts into a separate mesh. Because each mesh is generated in full from these values rather than fitted to the visible surfaces, it includes unobserved parts (e.g. building's roof and rear). The scene is then audited by explicit checks that detect physical errors, such as floating vehicles, and mismatches with the input frames. Finally, the agent fixes the failing objects by adjusting their specifications, and the loop repeats until all checks are passed or an iteration budget is exhausted. This results in scene models that are complete and decomposable. To evaluate completeness despite the lack of complete geometric ground truth, we augment nuScenes and KITTI-360 with building layouts from open map data. Experiments on these datasets and SS3DM show that ARC3D recovers more complete geometry than existing reconstruction methods and, compared to a general-purpose coding agent, places objects more plausibly and aligns better with the input frames. Project page: https://nicolasugrinovic.github.io/ARC3D/
