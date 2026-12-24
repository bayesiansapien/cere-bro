---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.37715
url: https://huggingface.co/papers/2612.37715
arxiv_url: https://arxiv.org/abs/2612.37715
date: 2026-12-23
---

# Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing

Camera-controlled video diffusion models re-render a monocular video of a dynamic scene along a novel camera trajectory. Along multiple trajectories, however, they generate each view independently, and the views are inconsistent in the unobserved regions, those not visible in the input video. Existing approaches either train on scarce multi-view video data or warp the views with error-prone depth. We present Camsistency, a training-free framework that adds no geometry estimation to the backbone, and instead uses the geometric correspondences implicit in its attention. Our key insight is that the attention of a frozen camera-controlled model already separates unobserved from observed content, and locates the corresponding content in a previously generated view. Building on this, a grounding gate detects the unobserved tokens of each new view, and cross-view attention routing aligns only their content with a previously generated view, keeping the observed regions faithful to the input video. Across three backbones from two model families, Camsistency increases the ratio of matched pixels between views in unobserved regions by up to 2.8x, outperforms methods that enforce consistency through explicit geometry, and improves the held-out PSNR of 4D reconstruction in these regions by up to 4.2 dB.
