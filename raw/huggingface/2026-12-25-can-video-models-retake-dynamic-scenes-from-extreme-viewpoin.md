---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.41441
url: https://huggingface.co/papers/2612.41441
arxiv_url: https://arxiv.org/abs/2612.41441
date: 2026-12-25
---

# Can Video Models Retake Dynamic Scenes from Extreme Viewpoints?

Camera redirection aims to replay a monocular source video along a target trajectory. Recent video models generate plausible redirected videos, but evaluations miss clear failures. A generated video may ignore the trajectory, distort the moving subject, or misplace it in the target view. Reliable evaluation needs references along the trajectory, yet existing sources are limited. Synthetic data has a domain gap, multi-camera capture covers only recorded views, and most internet videos come from a single camera. As a result, evaluations on real videos rely on realism or semantic metrics, which do not measure camera following or subject preservation. To tackle this, we introduce RetakeBench, an object-centric benchmark for evaluating camera redirection of real dynamic videos under extreme viewpoint changes. Its training-free pipeline builds pseudo-4D ground truth by reconstructing each source video as a 4D scene and completing the moving subject, so the same dynamics can be retaken along multiple trajectories. Based on this ground truth, we measure camera accuracy and propose object fidelity. On 83 cases and seven models, CLIP, FID/FVD, and VBench often reward videos that miss the trajectory or break the subject, whereas our metrics agree with human judgment.
