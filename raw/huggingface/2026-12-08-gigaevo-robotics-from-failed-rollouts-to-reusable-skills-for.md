---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.02290
url: https://huggingface.co/papers/2612.02290
arxiv_url: https://arxiv.org/abs/2612.02290
date: 2026-12-08
---

# GigaEvo-Robotics: From Failed Rollouts to Reusable Skills for Long-Horizon Tasks in Simulation and on Real Robots

Developing reliable robot controllers for long-horizon manipulation requires iterative debugging, task-specific adaptation, and the reuse of previously acquired capabilities. We introduce GigaEvo-Robotics, an agentic evolutionary framework for the automated development, refinement, and reuse of robot controllers. The framework combines coding agents, rollout-driven program refinement, and quality-diversity search to evolve executable closed-loop controllers operating on RGB or RGB-D observations and proprioception. Evaluating each offspring and its parent on identical task configurations yields paired rollouts that reveal improvements and regressions and guide evolutionary selection. Experience accumulated during search is distilled into a persistent library of executable skills, textual insights, and complete planners, allowing subsequent searches to build upon previously developed solutions. We conduct an extensive evaluation of GigaEvo-Robotics on long-horizon mobile manipulation, with evolved planners achieving a mean task-level Q-score of 0.689 across the 14 reported BEHAVIOR-1K tasks and perform manipulation tasks in previously unseen RoboCasa365 kitchens without further adaptation. We also evaluate real-to-sim-to-real transfer across different robot embodiments and test the controllers on memory-intensive tabletop tasks, where they achieve 98.36% success across 90 MIKASA-Robo-VLA tasks and 99.63% on RoboMME Original. Project website: https://gigaevo-robotics.com/
