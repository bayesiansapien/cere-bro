---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.12963
url: https://huggingface.co/papers/2612.12963
arxiv_url: https://arxiv.org/abs/2612.12963
date: 2026-12-16
---

# WildTrack3D: Metric 3D Tracking in the Wild

To understand the physical world, vision models must reason about objects not just as they appear in individual 2D frames, but as they persist and evolve through 3D space and time. Although it is possible today to track 3D objects by combining 2D tracking methods with single-frame 3D detection, independently estimating geometry in each frame fails to exploit information accumulated across observations. We introduce WildTrack3D, a model for promptable in-the-wild 3D object tracking that maintains both object identity and geometric information over time. WildTrack3D combines a promptable video tracker with a depth-anchored 3D prediction head and an object-centric 3D memory of earlier frames, which keeps the predicted boxes consistent over time. To support training across diverse objects and motion patterns, we introduce WildTrack3D-2M, a collection of 238K videos and 2.29M object tracks from fourteen sources, including four newly constructed datasets. WildTrack3D substantially outperforms the strongest baseline, a promptable 2D tracker whose masks are lifted to 3D boxes with depth in every frame, achieving 37.4 vs. 26.6 3D AUC with depth input on evaluation datasets drawn from training domains and 49.0 vs. 30.5 on datasets excluded from video training. We will release our code, models, and the newly constructed datasets.
