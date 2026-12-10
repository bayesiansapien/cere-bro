---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13496
url: https://huggingface.co/papers/2612.13496
arxiv_url: https://arxiv.org/abs/2612.13496
date: 2026-12-09
---

# Sample&Fuse: Enhancing Feed-Forward 3D Gaussian Splatting Renders with Per-Ray Depth Distributions

Feed-forward 3D Gaussian Splatting (3DGS) reconstructs a scene from a few input images in a single pass, but its novel-view renders often lack fine details that the nearby input views clearly capture. Many render enhancers rely on generative priors that are prone to hallucinations, and those that use the input views locate details by image matching or near a single depth per pixel, which can be unreliable where the reconstruction is inaccurate. Our key insight is that even there, the Gaussians tell us where to look in the input views: along each target ray, their compositing weights define a distribution over candidate depths that carries more information than any single depth. Building on this, we introduce Sample&Fuse, a single-pass, feed-forward enhancer that (1) samples the input views at several depths drawn from this distribution and (2) learns, for each target pixel, how to fuse the sampled colors with the render. Sample&Fuse achieves the highest PSNR among evaluated enhancers on the same renders. A single network trained on renders from one feed-forward model improves unseen backbones without retraining, reducing LPIPS by 38% on average at six input views. It transfers zero-shot to new datasets and 4K renders.
