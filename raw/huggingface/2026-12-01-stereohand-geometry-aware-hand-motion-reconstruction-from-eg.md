---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.771942+00:00
arxiv_id: 2611.36203
url: https://huggingface.co/papers/2611.36203
arxiv_url: https://arxiv.org/abs/2611.36203
date: 2026-12-01
---

# StereoHand: Geometry-Aware Hand Motion Reconstruction from Egocentric Stereo Videos

Recovering metric world-space hand motion from egocentric video provides essential geometric demonstrations for embodied learning. Monocular approaches achieve plausible 2D alignment but incur centimeter-scale errors in absolute 3D position, whereas calibrated stereo remains vulnerable to camera tracking drift that corrupts world-space trajectories. To overcome both limitations, we present StereoHand, a unified framework that jointly resolves metric hand localization and stereo camera tracking through a shared geometric foundation model. Specifically, we fuse geometric and stereo foundation features through cross-view alignment and reliability gating to regress MANO parameters in metric camera coordinates. Simultaneously, dense matching descriptors from the same geometric backbone drive a stereo SLAM backend, constraining local rig bundle adjustment and a global keyframe graph with cross-view and temporal correspondences. Across in-domain and out-of-domain benchmarks, StereoHand reduces Abs-MPJPE from 161.05 mm for ACE-Ego-Hand to 16.24 mm on GenHumanEgo and lowers ATE RMSE by 90.3% relative to stereo DROID-SLAM on EgoSuite. Ultimately, by coupling feed-forward geometric priors with explicit stereo constraints, StereoHand delivers accurate, globally consistent hand trajectories for embodied learning.
