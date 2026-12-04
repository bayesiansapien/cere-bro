---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.122602+00:00
arxiv_id: 2612.04359
url: https://huggingface.co/papers/2612.04359
arxiv_url: https://arxiv.org/abs/2612.04359
date: 2026-12-03
---

# WAMderer: Spatially Grounded World-Action Model for Coherent Traversals

Imagining traversals from sparse egocentric observations and a goal image requires predicting where to move and what to see. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the video. We introduce WAMderer, a spatially grounded world-action generation framework that jointly models camera motion and visual observations using image-aligned camera-ray tokens and shared spatiotemporal positional encoding. To capture 3D scene structure, we further introduce an auxiliary depth branch predicting depth from shared features. We incorporate goal-relative supervision to encourage movement toward the destination, and develop a geometry-guided residual consistency loss to promote coherent visual predictions across viewpoints. We construct a CARLA traversal dataset with aligned RGB, depth, and camera poses, and evaluate video-action coherence by comparing predicted trajectories with motion recovered from generated videos. Experiments on synthetic and unseen real-world benchmarks demonstrate superior performance across most metrics. Our code will be publicly released.
