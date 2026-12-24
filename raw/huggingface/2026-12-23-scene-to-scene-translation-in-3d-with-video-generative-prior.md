---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.36757
url: https://huggingface.co/papers/2612.36757
arxiv_url: https://arxiv.org/abs/2612.36757
date: 2026-12-23
---

# Scene-to-Scene Translation in 3D with Video Generative Priors

Scene-to-scene translation seeks to alter a 3D scene's appearance consistently across viewpoints, yet collecting paired multi-view editing data at scale remains a bottleneck. We present S2S3D, a unified framework that pairs an image editor for editing sparse anchor views with a shared video generative prior for multi-view propagation. Our key insight is that fitting edited anchors to a decolorized Gaussian scene casts multi-view propagation as geometry-conditioned video completion, enabling us to fine-tune the video prior only on unedited videos. Throughout generation, the Gaussian scene serves as an evolving spatial memory: with geometry fixed, it accumulates generated appearance across clips and renders updated views to condition subsequent clips. Finally, joint geometry and appearance fitting consolidates the generated video into a renderable scene. Without task-specific retraining, S2S3D matches specialized methods across artistic stylization, interior redesign, environmental changes, and lighting modification. Project Page: https://yuheng.ink/project-page/scene-to-scene/.
