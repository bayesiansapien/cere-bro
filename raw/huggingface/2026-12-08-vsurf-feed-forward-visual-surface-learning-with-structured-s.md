---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10398
url: https://huggingface.co/papers/2612.10398
arxiv_url: https://arxiv.org/abs/2612.10398
date: 2026-12-08
---

# VSurf: Feed-forward Visual Surface Learning with Structured Scene States

Recovering coherent 3D surfaces from multi-view images is a fundamental task in computer vision. Existing visual geometry transformers produce redundant and potentially inconsistent per-view pointmaps, while methods based on spatially unstructured global states struggle to preserve fine-grained geometric details. In this work, we introduce VSurf, a feed-forward framework that reconstructs coherent 3D surfaces from unposed multi-view images. VSurf consolidates noisy multi-view geometry predictions into Structured Scene States, a spatially organized sparse 3D representation that enables global geometric reasoning while preserving local surface details. Specifically, VSurf employs contractive voxelization to accommodate unbounded geometry, followed by a voxel transformer that interleaves global voxel self-attention with cross-attention to frontend context features. We further incorporate 3D geometric priors into cross-attention through a parameter-free positional embedding that lifts frontend context tokens into a shared 3D coordinate space. The resulting scene states are progressively upsampled through a sparse convolutional surface decoder to recover detailed, surface-aligned oriented points.Extensive experiments across diverse datasets demonstrate that VSurf achieves superior geometric accuracy and surface normal consistency over existing feed-forward methods, with consistent improvements across multiple geometry transformer frontends. Project page: https://v-surf.github.io/.
