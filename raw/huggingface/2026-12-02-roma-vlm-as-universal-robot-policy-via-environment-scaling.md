---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.41797
url: https://huggingface.co/papers/2611.41797
arxiv_url: https://arxiv.org/abs/2611.41797
date: 2026-12-02
---

# RoMA: VLM as Universal Robot Policy via Environment Scaling

Everyday world knowledge, coding, 2D grounding, and mathematics already give vision-language models (VLMs) the capabilities to model 3D physical scenes in code and infer 3D geometry from RGB images. We introduce RoMA, showing that VLMs can turn these native capabilities into both an agentic world model and an end-to-end robot policy. (i) VLM as agentic world model: a VLM coding agent synthesizes 5,000 executable simulation environments, each with an automatically verified success check, enabling RoMA-27B to train with zero external robot data or human demonstrations. (ii) VLM as robot policy: post-training Qwen3.8-27B inside these environments activates closed-loop physical reasoning, combining native 2D grounding, calibrated math over numerical camera and robot inputs, and iterative feedback to plan primitive actions without external perception tools while preserving multimodal and mathematical reasoning on seven benchmarks. (iii) Zero-shot transfer: RoMA-27B transfers directly to unseen simulators, hardware setups, and the real world. Scaling the pool from 100 to 5,000 environments lifts LIBERO-Pro success from 11.07% to 56.07%, with Spatial reaching 70.8% and surpassing policies trained directly with RL on LIBERO. On RoboLab-120, RoMA-27B achieves the highest overall success at 39.3% and a 53.0 Score, outperforming both DROID-trained policies and Isaac Sim RL models. In the real world, it achieves 76.7% success across 30 trials on high-precision tasks including tight-clearance insertion, upright stacking, and multi-stage manipulation. These results show that VLMs can both model physical worlds and act zero-shot via environment scaling, offering a direct path toward universal robot policies.
