---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10935
url: https://huggingface.co/papers/2612.10935
arxiv_url: https://arxiv.org/abs/2612.10935
date: 2026-12-08
---

# ManyUp: Multi-View Any Feature Upsampling

Lifting 2D features from pretrained visual foundation models (VFMs) onto reconstructed 3D geometry is a compelling paradigm for open-world 3D scene understanding, yet it faces two tightly coupled challenges: coarse patch resolution and cross-view inconsistency. Existing approaches address these issues in isolation. We introduce ManyUp (Multi-view Any Feature Upsampling), a feature-agnostic framework that jointly upsamples and aggregates multi-view features from any frozen VFM in a single feed-forward pass. Learning correspondences implicitly via all-to-all cross-view attention scales poorly to dense pixel queries and tends to overfit to a specific backbone. Instead, we use dense 3D pointmaps readily available from geometric foundation models as an explicit geometric bridge across views. Specifically, ManyUp extends the local 2D window attention to a multi-view 3D neighborhood, in which each high-resolution pixel query attends to its K nearest 3D patches across all views. Trained once, ManyUp generalizes zero-shot to unseen VFMs while preserving their native feature spaces. Across 2D and 3D tasks including open-vocabulary segmentation, mask transfer, part segmentation, part-aware grasping, and robot manipulation policy learning, ManyUp consistently outperforms prior upsampling and lifting baselines, and matches or surpasses recent self-supervised 3D foundation models under 3D linear probing.
