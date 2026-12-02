---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.768463+00:00
arxiv_id: 2611.35119
url: https://huggingface.co/papers/2611.35119
arxiv_url: https://arxiv.org/abs/2611.35119
date: 2026-12-01
---

# Metric 4D Modeling for Embodied Perception

Metric 3D geometry and motion are essential for embodied reasoning. Yet existing feedforward 4D models underuse synchronized views and calibrated cameras available to embodied systems. We introduce SCALE4D, a unified feedforward model that predicts metric 3D geometry and trajectories from single- or multiview videos, with optional camera conditioning. A shared point-query representation integrates spatiotemporal attention and cross-view fusion, while metric camera positional encoding incorporates calibrated geometry without compromising physical scale. Geometry-preserving scale augmentation encourages the model to use camera baselines for metric prediction. Beyond supervised learning, SCALE4D's flexible camera conditioning enables asymmetric self-training, where stronger camera-conditioned predictions supervise RGB-only inference on unlabeled videos. Across egocentric and robotic benchmarks, SCALE4D achieves strong metric tracking and depth without ground-truth scale alignment. We further demonstrate zero-shot generalization to larger numbers of views, with performance continuing to improve beyond the maximum of three views seen during training.
