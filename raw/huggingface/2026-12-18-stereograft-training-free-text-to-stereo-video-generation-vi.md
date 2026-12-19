---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.29130
url: https://huggingface.co/papers/2612.29130
arxiv_url: https://arxiv.org/abs/2612.29130
date: 2026-12-18
---

# StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching

Stereoscopic video generation requires two views that agree on shared surfaces while coherently synthesizing regions visible to only one eye. We present StereoGraft, a training-free method that turns frozen text-to-video models into controllable stereo video generators. Our key observation is that depth estimated from intermediate video predictions stabilizes early in sampling, before fine appearance details emerge. This enables us to branch a right view from the left view's ongoing sampling trajectory through depth-guided latent warping, leaving most sampling steps available to synthesize newly visible regions. To maintain agreement as both views develop, we introduce a donor chain: periodic refreshes align shared surfaces with the evolving left view while preserving the right branch's own predictions in disoccluded regions. This mechanism supports concurrent sampling without modifying the generator's weights or architecture. The same approach converts existing videos to stereo through inversion, with direct control over stereo separation in both tasks. Experiments on Wan 2.1 and LTX-2.3 demonstrate the method's applicability across video backbones. On Wan 2.1, StereoGraft achieves the best stereo-quality and right-view image-quality scores among the evaluated methods at all four tested disparity settings in both tasks. Compared with the closest training-free baseline, it reduces multi-view inconsistency by 18-22% in real-video conversion, and generates stereo videos from text in less than half the time.
