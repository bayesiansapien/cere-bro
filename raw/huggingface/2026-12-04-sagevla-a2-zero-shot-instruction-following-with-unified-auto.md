---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.06090
url: https://huggingface.co/papers/2612.06090
arxiv_url: https://arxiv.org/abs/2612.06090
date: 2026-12-04
---

# SageVLA-A2: Zero-Shot Instruction Following with Unified Autoregressive Reasoning

How training data are organized shapes what a model learns. We introduce SageVLA-A2, an embodied foundation model centered on unified any-to-any autoregressive reasoning. Within one autoregressive vision-language backbone, \ours models long visual history, multimodal embodied reasoning, and discrete actions in a shared token space, paired with a lightweight flow-matching decoder for low-latency continuous control. Conditioned on historical frames, the backbone generates structured text reasoning over completed steps, scene state, and immediate subtasks, while modeling future images and actions in both forward and inverse orders to internalize physical dynamics and goal-directed planning. Trained on roughly 18,000 hours of robot demonstrations and three million multimodal question-answer pairs, a single checkpoint executes completely new manipulation tasks zero-shot on its pre-training robots, ARX-ACONE and ARX-LIFT2, across mostly unseen objects and randomized placements without task-specific post-training, and uses visual history to recover from failed grasps. It also adapts via fine-tuning to dexterous embodiments and video demonstrations, and performs well on X2Real, RoboDojo, and WET-OP Bench. We open-source the pretrained model and code.
