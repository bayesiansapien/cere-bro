---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.045146+00:00
arxiv_id: 2612.01730
url: https://huggingface.co/papers/2612.01730
arxiv_url: https://arxiv.org/abs/2612.01730
date: 2026-12-07
---

# Xiaomi-Robotics-U1: Controllable Multi-View Generation and Editing for Embodied Intelligence

Visual diversity is essential for learning robot policies from limited demonstrations, but language-controlled editing must preserve fine details and consistency across robot cameras. We present Xiaomi-Robotics-U1, a 34B-parameter autoregressive model for embodied multi-view editing. To our knowledge, U1 is the first general embodied editor to support shape-preserving transfer, replacement, addition, removal, and spatial movement through a single interface that takes multi-view images and an instruction and returns edited multi-view images. This extends style transfer conditioned on intermediate representations to a broader range of scene edits. We train U1 jointly on editing, state-conditioned multi-view scene generation from robot proprioception and scene descriptions, and general image synthesis. This teaches the model robot arm configurations and cross-camera geometry. We then refine editing control with VLM-rewarded GRPO and self-distillation. On a 336-case benchmark scored by Gemini 4 Argon, U1 achieves the highest scores for instruction following (6.75/10) and multi-view consistency (6.54/10) among nine general editors, including Nano Banana 2.1 and GPT-Image-2.5-Sunburst. Co-training XR-1 policies on edited observations without downstream filtering raises out-of-distribution success from 4.4% to 16.3% across 12 simulated generalization tasks in RoboDojo and from 11.1% to 82.2% across five real-robot tasks, with 1-8 hours of demonstrations per real-robot task. The augmented policies also follow instructions more reliably under visual shifts, selecting target objects while ignoring distractors. Code and checkpoints are available at https://robotics.xiaomi.com/xiaomi-robotics-u1.html.
