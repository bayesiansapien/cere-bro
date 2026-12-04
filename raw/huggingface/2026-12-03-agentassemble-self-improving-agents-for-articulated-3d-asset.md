---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.125854+00:00
arxiv_id: 2611.40798
url: https://huggingface.co/papers/2611.40798
arxiv_url: https://arxiv.org/abs/2611.40798
date: 2026-12-03
---

# AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly

Articulated 3D assets, doors, drawers, faucets, appliances, are essential ingredients for physical simulation, embodied AI training, and interactive content, yet authoring them remains expensive, because every part must be placed at the right pose and scale and every joint must be given the right pivot and axis. Feed-forward models are trained on a fixed set of categories and struggle with out-of-distribution objects, and procedural scripts must be written by hand for every new category. LLM agents that operate 3D tools generalize further, but they follow a procedure that a human writes once, so the same mistakes recur on every object. We instead let this procedure, the agent's Skill, improve from its own experience. An LLM-driven agent is given separate part meshes, a reference image, and a kinematic template, and must produce a valid description file. We present AgentAssemble, a self-improvement framework with two nested loops. In the inner Runtime Assembly Loop, an Executor agent assembles the parts under the current Skill, while a Runtime Validator script checks intermediate results without ground truth. In the outer Self-Improvement Loop, a GT-based Evaluator script scores each predicted URDF kinematically, invariant to naming, axis sign, and offset placement, and a Skill Evolver agent rewrites the Skill, including its checks and helper tools, from the resulting diagnostics. Both loops run on a lightweight, agent-native simulation and rendering engine on which many agents assemble in parallel. We also introduce ArtiAssembly, a benchmark of 300 articulated objects with ground-truth URDFs and sanitized part meshes. Experiments show that, through self-improvement alone and without any human edit, AgentAssemble raises the fitness on objects of held-out categories from 0.474 to 0.681, and that the improved Skill transfers to other Executor models.
