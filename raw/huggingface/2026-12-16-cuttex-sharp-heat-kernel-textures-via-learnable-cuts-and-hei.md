---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.07945
url: https://huggingface.co/papers/2612.07945
arxiv_url: https://arxiv.org/abs/2612.07945
date: 2026-12-16
---

# CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights

Heat Kernel Textures (HKTex) represents mesh appearance directly on the surface using learnable anisotropic heat kernels, avoiding UV seams and parameterization distortion. However, their approximately elliptical footprints and gradually decaying responses leak color across sharp boundaries, resulting in blur and artifacts. HKTex uses signed color residuals to compensate for this leakage, but doing so can trigger chains of compensatory updates among overlapping kernels, propagating errors into surrounding regions; clamping out-of-range RGB values further blocks gradients. We introduce CutTex, which learns a cut line for each kernel to cut away unwanted color influence and capture sharp transitions in text, barcodes, and high-contrast graphics. Instead of signed color residuals, CutTex blends directly learned RGB colors in [0,1]. To retain flexible control over this blend, we introduce learnable virtual heights: higher kernels suppress lower kernels' color contributions, providing layer-like control without changing geometry. We adapt HKTex's optimization to the augmented kernels and store cut parameters only for kernels that use them, limiting storage overhead. Experiments demonstrate improved reconstruction quality on both objects with sharp texture boundaries and general textured objects. Our code is publicly available at https://github.com/lhyfst/CutTex.
