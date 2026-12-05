---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05163
url: https://huggingface.co/papers/2612.05163
arxiv_url: https://arxiv.org/abs/2612.05163
date: 2026-12-04
---

# From Visual Questions to Execution: Learning Embodied Agents via Evidence-Grounded Agentic Post-Training

Embodied agents must acquire and interpret visual evidence to act reliably in changing environments. While perception and spatial tools can supply such evidence, effective use requires learning when to invoke them, how to combine their outputs, and how to respond to execution feedback. We introduce EviPilot, a VLM trained through a unified code-based harness that connects visual reasoning and environment interaction. A persistent Python workspace enables the model to compose tools, compute over their outputs, and reuse intermediate results. Training combines cold-start supervised fine-tuning with agentic reinforcement learning guided by verifiable answer rewards. Visual inputs remain fixed during training, but reasoning is interactive: the model executes code, inspects feedback, and revises its computations. The resulting policy transfers to VIGIL and EmbodiedBench without simulator rollouts during post-training. Across 12 visual benchmarks and closed-loop embodied evaluations, EviPilot improves results over the base VLM using the same harness. Trajectory analyses reveal task-dependent tool use, feedback-guided revision, and evidence acquisition from updated observations. Additional RL on VIGIL training tasks further improves performance. These results establish visual-question training as a practical route to learning evidence-use capabilities for embodied execution.
