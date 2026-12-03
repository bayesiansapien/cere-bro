---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.36991
url: https://huggingface.co/papers/2611.36991
arxiv_url: https://arxiv.org/abs/2611.36991
date: 2026-12-02
---

# Rattan: Growing Meshes with Structured Discrete Flows

Generative modeling of unstructured meshes requires learning a distribution over vertex sets of varying cardinality and their combinatorial connectivity. Existing approaches typically transform meshes into alternative representations: autoregressive models serialize meshes into sequences, imposing an artificial ordering, while latent diffusion models rely on specialized autoencoders to map discrete mesh structures into continuous latent spaces. In contrast, we introduce Rattan: a unified continuous-time Markov chain (CTMC) framework that generates meshes from scratch through progressive discrete structural transitions. This supports native, parallelizable mesh generation without serialization or learned latents. Specifically, Octree Flow expands an octree across depths to adaptively resolve variable-cardinality vertices, while Edge Flow progressively inserts edges via vertex-centered proposals to establish sparse connectivity. On point-cloud-conditioned benchmarks, Octree Flow and Edge Flow each surpass prior state-of-the-art counterparts, and together Rattan outperforms existing methods by a large margin, including when converting generated dense meshes into compact artistic meshes, while converging up to an order of magnitude faster in training across vertex and connectivity generation. Rattan further generalizes to single-image-to-mesh generation with better geometric and topological quality. More broadly, our formulation offers a general recipe for variable-cardinality structures grown through discrete transitions.
