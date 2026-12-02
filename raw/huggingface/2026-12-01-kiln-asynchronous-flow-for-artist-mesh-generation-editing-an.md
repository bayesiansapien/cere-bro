---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.651764+00:00
arxiv_id: 2611.37349
url: https://huggingface.co/papers/2611.37349
arxiv_url: https://arxiv.org/abs/2611.37349
date: 2026-12-01
---

# Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement

Recent advances in artist-style mesh generation have demonstrated the potential of diffusion models built on continuous mesh representations. Despite this progress, preserving topological integrity while enabling local editing and explicit complexity control remains challenging: existing methods frequently suffer from fragmented surfaces or holes, and offer limited support for localized revisions. In this paper, we present Kiln, a shape-conditioned framework for mesh generation, editing, and refinement. Specifically, Kiln introduces a spatially addressable mesh variational autoencoder (VAE) that binds vertex latents to 3D anchors, paired with an asynchronous flow matching model that selectively updates target states while keeping the rest fixed. This design enables seamless local editing, topology refinement, and explicit control over vertex count within a unified architecture supporting both triangle and quad meshes. Extensive experiments demonstrate that Kiln achieves competitive geometric fidelity and superior topological quality across both triangle and quad mesh generation tasks, while showcasing strong capabilities in local editing and topology refinement.
