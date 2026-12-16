---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18985
url: https://huggingface.co/papers/2612.18985
arxiv_url: https://arxiv.org/abs/2612.18985
date: 2026-12-15
---

# Action-Conditioned Video World Model as a Generalist Robotic Data Platform

A realistic robot video does not tell a learner which actions were commanded or whether task success was verified. We build Echo-RoboWorld, a robotic data platform that adapts an action-conditioned video world model to head-camera views and projects synchronized end-effector targets into each view to guide both arms. Each audited H-pack pairs the complete generated clip with its original commanded actions and source provenance, without assigning a task success label. On shared WorldArena scenes, Echo-RoboWorld achieves higher aesthetic quality (AQ) and lower FID and FVD than open baselines conditioned on text and an initial frame. In ERWBench's motion-focused evaluation, it outperforms DreamDojo with an Overall score of 75.32 versus 58.79. To probe action following, we hold or reverse the commanded trajectory and generate counterfactual futures from the same initial frame. During continued world-action pretraining at a fixed update count, expanding Mixture-H from 10k to 982k distinct windows monotonically reduces held-out action loss from 0.02561 to 0.00781. In a RoboTwin fine-tuning pilot, replacing 20% of simulator head views raises clean Elo by +52 over simulator-only training, whereas larger quotas hurt clean performance despite gains under randomization. Together, these results point to a single world model as a data platform for both pretraining and task fine-tuning.
