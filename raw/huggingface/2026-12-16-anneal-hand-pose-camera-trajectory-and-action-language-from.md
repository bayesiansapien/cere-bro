---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24835
url: https://huggingface.co/papers/2612.24835
arxiv_url: https://arxiv.org/abs/2612.24835
date: 2026-12-16
---

# Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video

Scaling dexterous robot manipulation from human egocentric video requires converting raw RGB recordings into frame-aligned supervision: metric 3D poses for both hands and the head camera, paired with per-hand action language on the same timeline. Existing multi-model pipelines chain independent detectors, SLAM, depth estimators, and VLMs that compound occlusion dropouts, scale drift, and cross-modal desynchronization. We present Anneal, a unified egocentric video annotator built by parameter-efficient adaptation of a single frozen Cosmos 3 Mixture-of-Transformers (MoT) world model to predict action language, bimanual 3D hand pose, and metric head-camera trajectory at once across monocular and synchronized stereo RGB streams. Processing a video clip at a time in one pass amortizes the 15.2B backbone into 6.7 s per 16-second clip on one GPU via deterministic single-forward action readout, while bidirectional temporal context and pretrained world priors provide implicit infilling against occlusion without any hand detector. The generation tower regresses continuous 3D hand skeletons and metric camera motion with camera-intrinsics conditioning; the understanding tower emits untimed macro activities interleaved with dual-slot per-hand timelines. Across ARCTIC, HOT3D, and EgoStandard, Anneal achieves 1.000 / 0.992 / 1.000 hand frame accuracy, 15.33 / 15.22 / 9.19 mm penalized 3D pose error (MP-p), and native metric camera trajectories (0.941 / 0.987 arc-length ratio; 14.4 and 13.3 mm translation RPE with lightweight KLT bundle adjustment). We introduce AnnealBench (49 egocentric manipulation clips), where Anneal scores 69.33 overall (+7.47 over unadapted Cosmos 3, comparable to GPT-6.3 Astra at 72.39, with top 0.820 transition precision). Scaling training data to 20,000 hours cuts wrist error by 61% (57.9 to 22.5 mm) and finger error by 48% (12.7 to 6.6 mm) log-linearly without saturation.
