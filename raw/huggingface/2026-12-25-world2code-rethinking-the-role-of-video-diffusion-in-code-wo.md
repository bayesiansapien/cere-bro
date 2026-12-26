---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.41084
url: https://huggingface.co/papers/2612.41084
arxiv_url: https://arxiv.org/abs/2612.41084
date: 2026-12-25
---

# World2Code: Rethinking the Role of Video Diffusion in Code World Models

Video world models leverage video diffusion models to generate dynamic and interactive virtual worlds, yet struggle to maintain persistent world states and causal consistency. Code World Models (CWMs) address these challenges through executable code and explicit 3D proxies. However, their reliance on detailed geometric proxies makes complex dynamics costly to model and often reduces video models to passive renderers. We introduce World2Code, a framework that integrates coarse-conditioned or freely generated video with inverse code world modeling to achieve both world controllability and generative flexibility. Our key idea is to leverage video models for world creation and dynamic event generation, while using executable code to maintain persistent states and govern causal interactions. Starting from a real-world, coarse-conditioned, or freely generated video, World2Code recovers an executable world with editable physical properties, interaction rules, and autonomous agent policies through geometric reconstruction, semantic reasoning, and physics-based verification. During world evolution, we introduce coarse-grained event proxies that allow video models to synthesize complex motions, interactions, and secondary effects without explicitly modeling every detail. Inspired by recursive self-improvement (RSI), we establish a feedback loop between video generation and inverse world modeling, progressively converting generated content into explicitly controllable world states. Qualitative results across diverse scenes demonstrate that World2Code transforms monocular videos into interactive 3D worlds supporting free exploration, causal interventions, and rich dynamic generation.
