---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.10413
url: https://huggingface.co/papers/2612.10413
arxiv_url: https://arxiv.org/abs/2612.10413
date: 2026-12-15
---

# SuperArt: Articulated Object Decomposition with Consistent Superquadrics

Superquadric decomposition provides compact and interpretable representations of 3D objects. Recent works have explored superquadrics for jointly modeling the geometry and motion of articulated objects through per-instance optimization. Meanwhile, current feed-forward methods process point clouds from each articulation state independently, making it difficult to obtain consistent decompositions and recover motion. To this end, we present SuperArt, a framework that jointly recovers a shared superquadric decomposition and articulated motion from multi-state point clouds. It alternates attention within and across states to predict shared geometry and groups superquadrics that move together. Each group is assigned a shared screw axis and state-specific joint parameters. On PartNet-Mobility, it achieves competitive L1 Chamfer errors with less variation across states than per-state decomposition methods. Beyond reconstruction, our superquadric representation yields more accurate articulation estimates than the baselines without primitive representations. We further demonstrate its applicability to robotic manipulation and rearticulable object generation.
