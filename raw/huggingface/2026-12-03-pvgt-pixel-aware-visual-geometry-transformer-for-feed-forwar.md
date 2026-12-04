---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.126796+00:00
arxiv_id: 2612.03790
url: https://huggingface.co/papers/2612.03790
arxiv_url: https://arxiv.org/abs/2612.03790
date: 2026-12-03
---

# PVGT: Pixel-Aware Visual Geometry Transformer for Feed-Forward 3D Reconstruction

Feed-forward 3D reconstruction models have made remarkable progress in recovering camera poses and dense geometry from unposed images. However, achieving fine-grained geometric consistency across views remains challenging because multi-view interactions predominantly operate on patch-level representations. We find that simply enlarging the same images by bicubic interpolation reduces depth errors near geometric boundaries, suggesting that patch-level attention underuses pixel-level cues already present in the input. Moreover, refining intermediate 2D matches with these fine-grained cues, as in coarse-to-fine matchers, does not consistently improve reconstruction, even when the matches become more accurate. Motivated by these observations, we propose PVGT, a Pixel-Aware Visual Geometry Transformer that couples a full-resolution pixel stream directly to cross-view attention without enlarging the input or increasing the global token count. Within each patch, PVGT repurposes existing attention heads as spatially anchored channels, pairing each sub-patch cell with one head for bidirectional exchange, in which cell features modulate queries, keys, and values while attention outputs update the cells with cross-view context. Extensive experiments demonstrate that PVGT achieves new state-of-the-art overall performance in both pose and depth across six benchmark datasets, raising mean pose AUC@3^circ from 46.5 to 51.5 and reducing mean depth AbsRel from 0.063 to 0.037 over its VGGT-Ω counterpart with only 0.8% additional parameters. We also transfer the core design to the DA3 model, improving its mean pose AUC@3^circ from 45.9 to 48.8. Code is available at https://github.com/YijingGuo-June/PVGT.
