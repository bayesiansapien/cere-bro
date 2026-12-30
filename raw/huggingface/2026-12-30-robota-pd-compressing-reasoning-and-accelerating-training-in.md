---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46308
url: https://huggingface.co/papers/2612.46308
arxiv_url: https://arxiv.org/abs/2612.46308
date: 2026-12-30
---

# Robota-PD: Compressing Reasoning and Accelerating Training in Robot-Use Agents via Privileged Distillation

Robot-use agents place a vision-language model (VLM) inside the control loop, where long chains of thought slow each step and reinforcement learning (RL) is expensive. We introduce Robota-PD, a privileged distillation method that reduces both costs within pure RL. A student and a frozen teacher from the same VLM family start from the same state. The teacher holds a privilege, either higher reasoning effort or simulator ground truth, and influences the student only through rewards and advantages. Robota-PD-Fast shortens the reasoning of an existing agent: low-effort success rises from 13.3% to 46.3% on LIBERO and from 17.7% to 29.3% on zero-shot RoboDojo, with 2.5-2.7x fewer thinking tokens per turn. Robota-PD-Lite trains a new agent through an explicit perception harness. From RGB alone, it reaches 72.7% on LIBERO three-suite in 4k+ GPU-hours, compared with 73.6% in 13k+ for the RL-trained agent PEAR. On all four suites, it reaches 71.3% in 6k+, compared with 74.4% in 20k+. It also lowers PEAR's 3D localization error on real images from 3.30 to 2.85 cm and preserves the general capabilities of the base model.
