---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.09231
url: https://huggingface.co/papers/2612.09231
arxiv_url: https://arxiv.org/abs/2612.09231
date: 2026-12-11
---

# OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling

The physical world is spatially three-dimensional, yet existing large-scale multimodal models are often built mostly around 1D, 2D and 2.5D modalities. To move toward a more complete and actionable understanding of physical reality, methods that natively model and generate across 1D, 2D, and 3D modalities are desirable. We present OmniDiMM, an any-to-any foundation model trained on diverse 3D including meshes, Gaussian splats, voxels, and NeRFs; 2D such as images; and 1D modalities like text. We develop tokenizers for diverse 3D modalities, such as triplanes of NeRF weights, UDFs, and 3DGS, that convert them into discrete tokens, which enables multimodal masked modeling for joint training. Out of the box, OmniDiMM can directly perform standard tasks such as novel-view image synthesis and 3D generation from images, where it matches or outperforms existing specialized methods. As an any-to-any model, it can also convert between different 3D representations, such as NeRF weights and UDFs, and generate various 3D modalities from 2D inputs, including DINOv2 features and surface normals. Joint training across 3D modalities also leads to improved transfer performance on downstream tasks such as grasping, classification, and object pose prediction. We scale to 1T tokens across 1M objects and a 1B-parameter model. Pretrained models, training code, and the multimodal dataset are available on the project page at https://omnidimm.epfl.ch/
