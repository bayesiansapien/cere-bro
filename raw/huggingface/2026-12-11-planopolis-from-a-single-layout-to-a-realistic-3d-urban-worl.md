---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16851
url: https://huggingface.co/papers/2612.16851
arxiv_url: https://arxiv.org/abs/2612.16851
date: 2026-12-11
---

# Planopolis: From a Single Layout to a Realistic 3D Urban World

Generating realistic 3D urban scenes from top-down layouts remains challenging, as existing approaches struggle to produce detailed geometry while faithfully preserving the input layout. Moreover, realistic appearance generation benefits from semantic guidance that is not readily available for newly generated geometry. We introduce Planopolis, a framework that generates detailed semantic urban meshes directly from semantic and height maps. Building upon a pretrained 3D generative model, we propose Cascaded Semantic Conditioning, which progressively integrates semantic conditioning and decoding across generation stages. Height-aware semantic distribution lifting guides sparse structure generation, while predicted voxel semantics guide shape generation and subsequent face semantic decoding. The resulting semantic meshes provide spatially aligned depth and semantic conditions for video diffusion, enabling realistic appearance generation along camera trajectories with flexible text-driven control. Extensive experiments across diverse urban layouts demonstrate that Planopolis achieves state-of-the-art layout adherence and structural coherence while producing realistic and semantically faithful urban appearances.
