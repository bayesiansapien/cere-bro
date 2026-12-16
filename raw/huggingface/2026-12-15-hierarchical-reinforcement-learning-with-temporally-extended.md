---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20272
url: https://huggingface.co/papers/2612.20272
arxiv_url: https://arxiv.org/abs/2612.20272
date: 2026-12-15
---

# Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models

World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Temporally-extended Latent Action World Model (Te-LAWM) and present a hierarchical model-based framework for goal-conditioned reinforcement learning that leverages it to generate subgoals for a value-based model-free policy. Our temporally-extended latent action model learns a multi-step action abstraction, a multi-step dynamics model conditioned on these abstract actions (the Te-LAWM), and a prior policy over the actions within a single objective. Subgoal planning is done by rolling out the prior policy within the Te-LAWM. We study the capabilities of our framework compared to representative model-based and model-free approaches for solving long-horizon tasks. Our approach matches or outperforms baselines in a variety of navigation and manipulation tasks, and does so by a large margin in long-horizon tasks that require stitching. Ablations show that autoregressive subgoal generation allows the agent to stitch together experience from different trajectories, and that temporal action abstraction is essential for scaling world model predictions to long horizons and large action spaces.
