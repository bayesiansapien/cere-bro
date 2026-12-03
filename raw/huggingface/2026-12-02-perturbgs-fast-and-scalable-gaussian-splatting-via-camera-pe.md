---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.39362
url: https://huggingface.co/papers/2611.39362
arxiv_url: https://arxiv.org/abs/2611.39362
date: 2026-12-02
---

# PerturbGS: Fast and Scalable Gaussian Splatting via Camera Perturbations

Fast and scalable 3D Gaussian Splatting (3DGS) reconstruction from unposed input views requires both computational efficiency and geometric reliability. With dense views, Structure-from-Motion (SfM) preprocessing dominates the total reconstruction time, and initializing Gaussians from the pixel-wise predictions of a 3D vision foundation model (3D-VFM) can exhaust GPU memory. With sparse views, wide baselines can cause SfM registration to fail, and pose and depth errors in the predictions of the 3D-VFM can introduce artifacts in novel views. We propose PerturbGS, a view-count-agnostic framework for fast and scalable 3DGS reconstruction from both dense and sparse views. Our key insight is to use camera perturbations to expose geometric ambiguity before and during 3DGS training. Before 3DGS training, our Camera-Perturbation-based Initialization (CPI) identifies depth-inconsistent point clouds through camera perturbations and removes them along with duplicate point clouds, yielding a compact initialization for 3DGS training. During 3DGS training, our Camera-Perturbation-based Adaptive density control (CPA) prunes Gaussians with low rendering contribution across input and perturbed views. Through camera perturbations, our CPA also groups Gaussians and densifies them group-wise, which limits the redundant growth of Gaussians. Our PerturbGS reconstructs 3D scenes from dense views where previous methods exhaust GPU memory and produces sharper novel views with reduced artifacts from sparse views.
