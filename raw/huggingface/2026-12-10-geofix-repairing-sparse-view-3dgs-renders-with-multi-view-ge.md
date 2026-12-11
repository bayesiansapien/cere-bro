---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.08438
url: https://huggingface.co/papers/2612.08438
arxiv_url: https://arxiv.org/abs/2612.08438
date: 2026-12-10
---

# GeoFix: Repairing Sparse-View 3DGS Renders with Multi-View Geometric Diffusion

Sparse-view 3D Gaussian splatting (3DGS) renders often suffer from floaters, blur, and missing geometry. Diffusion models adapted to refine 3DGS renders can mitigate such artifacts. However, refiners built on single-view or video diffusion models lack explicit geometric supervision and can hallucinate content inconsistent with the training views. We introduce GeoFix, which instead refines renders in the latent space of a geometric foundation model trained on multi-view 3D reconstruction tasks. This provides a geometry-aware representation for relating the degraded render to the training views. GeoFix also warps all training views into the target camera and uses the resulting pixel-aligned image, together with the nearest training views, to guide refinement. Our approach achieves state-of-the-art performance across a range of metrics and datasets, with the highest PSNR on the held-out DL3DV test set (20.44 vs. 18.13 dB for the best prior method) and on six unseen datasets, with the largest gains on nuScenes (19.89 vs. 17.54 dB) and RealEstate10K (23.36 vs. 21.17 dB).
