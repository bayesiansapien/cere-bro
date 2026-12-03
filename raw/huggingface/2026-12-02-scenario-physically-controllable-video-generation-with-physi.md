---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.39719
url: https://huggingface.co/papers/2611.39719
arxiv_url: https://arxiv.org/abs/2611.39719
date: 2026-12-02
---

# SCENARIO: Physically Controllable Video Generation with Physical Scene Guidance

Physically controllable video generation requires precise control over the motion and physical interactions of objects. Most existing methods are conditioned on motion and geometry and constrain only where objects move. Even though other methods add physical parameters for more precise control, these parameters alone cannot determine the actual interaction, because the interaction also depends on the scene relations between an object and its surroundings. To fill this gap, we propose SCENARIO, a video generation framework guided by structured physical scenes of 3D geometry, physical parameters, and object motion trajectories. Using these trajectories as spatiotemporal anchors, it extracts local scene relations, jointly encodes them with the physical parameters, and injects the features into a pretrained video diffusion backbone. To learn precise physical control, we build a data pipeline that strictly aligns visual assets with collision geometry and renders over 100K videos of rigid-body interactions in one-factor sweeps. To measure this control, we establish SCENARIO-Bench and the One-Factor Physics Sweep protocol, which compare generated and ground-truth responses to one-parameter changes. SCENARIO outperforms prior methods on multiple benchmarks in video quality and object-region fidelity and matches the ground-truth responses most closely, demonstrating the importance of physical scene guidance for physically controllable video generation.
