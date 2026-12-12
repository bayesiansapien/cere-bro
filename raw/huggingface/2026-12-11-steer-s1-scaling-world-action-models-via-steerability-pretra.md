---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.15277
url: https://huggingface.co/papers/2612.15277
arxiv_url: https://arxiv.org/abs/2612.15277
date: 2026-12-11
---

# Steer-S1: Scaling World-Action Models via Steerability Pretraining

Robotic manipulation requires both task-level reasoning and precise, efficient action execution. Vision-language models (VLMs) provide strong task understanding and long-horizon reasoning, but using them for direct robot control is costly and imprecise. World-action models (WAMs) and vision-language-action models (VLAs) execute manipulation efficiently through learned action priors, yet struggle to generalize to novel tasks. We introduce Steer-S1, a steerable WAM that combines these strengths by using an external VLM to specify what to do, which object to interact with, and how to move. Steer-S1 translates this guidance into precise actions while retaining the efficiency of learned action priors. We enable this capability through Steerability Pretraining on our 6,500-hour SteerData corpus, which aligns heterogeneous robot demonstrations with subtask instructions, target boxes, and 2D end-effector trajectories. We further propose Guidance Progress Modeling (GPM), which jointly predicts actions and future visual states to capture scene dynamics and progress toward the guided objective. As pretraining data scales, downstream success rises by 55 percentage points with our approach versus 11 points with standard WAM pretraining. In simulation, Steer-S1 achieves 80.1% overall success on RoboTwin 2.0 (+13.8 points in randomized scenes via VLM guidance) and leads on RoboDojo while using over 96% fewer VLM tokens and up to 22times less wall-clock time per episode than direct VLM control. In real-world experiments, it performs fine manipulation independently and achieves over 85% success on complex reasoning and in-context learning tasks with VLM guidance.
