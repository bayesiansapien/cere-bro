---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.01299
url: https://huggingface.co/papers/2612.01299
arxiv_url: https://arxiv.org/abs/2612.01299
date: 2026-12-11
---

# 4K4World: Photorealistic Feed-Forward 3D Gaussian Splatting at 4K Resolution

Feed-forward 3D Gaussian Splatting enables fast novel view synthesis, but scaling to a high resolution, like 4K or 2K, remains costly in memory and computation. We present 4K4World, a framework that reconstructs a 3D Gaussian scene for 4K novel-view rendering from fewer than 10 forward-facing 4K images in approximately 2 seconds. We first fuse multi-view observations in a sparse, non-uniform frustum voxel grid, reducing cross-view redundancy while allocating finer cells nearby and coarser cells farther away. We then progressively incorporate 2K and 4K image features into the fixed grid to update the Gaussian prediction and recover fine detail. Finally, a learned refiner uses differences between renderings and input images to update voxel features and correct the Gaussians. Trained only on DL3DV, 4K4World outperforms feed-forward and per-scene optimization baselines in novel-view synthesis quality across six real and synthetic datasets covering indoor and outdoor scenes.
