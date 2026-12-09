---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11656
url: https://huggingface.co/papers/2612.11656
arxiv_url: https://arxiv.org/abs/2612.11656
date: 2026-12-08
---

# UniWAVE: Unifying World as Video for Embodied Intelligence

World Action Models (WAMs) have emerged as a promising paradigm for embodied intelligence by leveraging video models to capture physical dynamics and guide robot behavior. However, the representation gap between video and robot actions often requires additional inverse dynamics models (IDMs) or action experts to translate generated videos into executable actions, leaving visual prediction and robot control loosely coupled. Recent approaches seek to bridge this gap by rendering actions directly in pixel space, enabling a shared representation for video generation and robot control. However, these methods typically rely on camera-dependent, multi-view generation capabilities acquired through specialized pretraining to recover 3D actions, limiting their generality across different robotic settings. Moreover, the high computational cost of multi-view video generation introduces substantial inference latency, making these methods impractical for closed-loop control. In this paper, we present UniWAVE (Unifying World As Video for Embodied Intelligence), a general, video-only framework for efficient and accurate closed-loop robot control. Specifically, we propose a robot-centric, compact, and camera-decoupled action video representation that enables direct action prediction through video models without imposing specific requirements on observation or action configurations. Other input modalities, such as point maps, can also be directly incorporated into our framework in video form. UniWAVE also supports policy generation, action-conditioned world modeling, and inverse dynamics modeling within a unified architecture, significantly outperforming respective baselines.
