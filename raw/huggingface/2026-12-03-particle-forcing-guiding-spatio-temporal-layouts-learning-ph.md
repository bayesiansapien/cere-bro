---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.126002+00:00
arxiv_id: 2611.37479
url: https://huggingface.co/papers/2611.37479
arxiv_url: https://arxiv.org/abs/2611.37479
date: 2026-12-03
---

# Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation

Generating physically coherent videos from a first frame, a scene description, and an action instruction requires coordinating subject motion with scene geometry and visibility over time. Existing methods commonly use image-plane motion, trajectories, geometry, or rendered outputs as control conditions. Three-dimensional spatial information plays a crucial role in guiding physically plausible video generation, as it helps resolve the inherent ambiguity of 2D visual conditions by providing cues about scene geometry, depth ordering, and occlusion relationships. We introduce ParForce, a physics-conditioned video generation framework that jointly guides spatial-temporal layouts using perspective particle state and a surface-depth condition. Obtaining fully paired supervision from real-world videos is inherently challenging, as monocular observations cannot uniquely recover the underlying 3D dynamics, particularly in regions involving occlusions and complex physical interactions. We construct scalable synthetic video-particle-depth triplets that provide spatially and temporally aligned motion and geometric supervision. We adopt a hybrid training strategy that incorporates real-world video-depth pairs to bridge the synthetic-to-real domain gap, enabling physics-aware video generation without requiring particle annotations from real-world scenes. Experiments across three video generation backbones demonstrate the effectiveness and generalizability of ParForce, achieving up to 74.4% lower FVD and 57.1% lower optical-flow Endpoint Error (EPE) compared with existing motion-conditioned approaches under matched backbone settings. Furthermore, we distill the particle-based dynamics modeling into a student model, enabling video generation from a first frame and text without explicitly estimating particle states at inference time and improving the Physics-IQ Verified score by 7.36 points.
