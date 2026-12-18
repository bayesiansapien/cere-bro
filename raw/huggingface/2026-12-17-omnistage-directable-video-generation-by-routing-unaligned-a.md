---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.163327+05:30
arxiv_id: 2612.06925
url: https://huggingface.co/papers/2612.06925
arxiv_url: https://arxiv.org/abs/2612.06925
date: 2026-12-17
---

# OmniStage: Directable Video Generation by Routing Unaligned Appearance References to Coarse 3D Geometry

Directable video generation requires models to natively incorporate independently supplied, unaligned appearance references for each foreground subject and the background while supporting precise scene and camera control. Existing multistage workflows pre-align references through intermediate keyframes, restricting this flexibility and risking information loss, inconsistencies between keyframes, and cascading errors. We introduce OmniStage, based on the idea that instance identity links frame-level geometric controls with persistent global appearance references. A single video diffusion model jointly learns appearance routing and video synthesis under 3D scene and camera control. Foreground appearance references are routed to designated instances in the geometric controls, while background references supply global context. All remain directly accessible throughout denoising. Since such paired training data are not naturally available, we develop an automated pipeline to derive geometric controls, instance correspondences, appearance references, and text from ordinary videos, providing supervision for this joint learning at scale. Reference augmentation simulates misalignment encountered during authoring, while the original videos remain as targets, requiring neither ground-truth 3D annotations nor synthetic target videos. Users can thus arrange and animate coarse 3D human and object models, specify camera trajectories, and independently assign appearance references. Experiments demonstrate performance competitive with or superior to state-of-the-art baselines across camera, human-motion, and object control, with high visual quality.
