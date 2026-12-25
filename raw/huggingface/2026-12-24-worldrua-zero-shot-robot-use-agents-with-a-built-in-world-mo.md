---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.38306
url: https://huggingface.co/papers/2612.38306
arxiv_url: https://arxiv.org/abs/2612.38306
date: 2026-12-24
---

# WorldRUA: Zero-Shot Robot-Use Agents with a Built-in World Model

Robot-use agents let an off-the-shelf language-model agent operate a robot through software, with no robot data and no training. A coding agent, however, owes much of its competence to its environment: a repository keeps what it has learned, and tests check a change before it ships. A robot's world offers neither and has no undo, so robot-use agents learn by trial and error on the robot and largely relearn in every task. We argue that the agent should grow its own world model while it acts, and present WorldRUA, which rehearses every program in this model and runs on the robot only the steps that the rehearsal certifies as safe. Growing the model raises three questions. How much to model: only enough to decide the next step, a criterion we call plan sufficiency, which yields a foveated model, coarse everywhere and precise where the next contact depends on it. When to look: only when a step cannot be certified; the model then names what is in doubt, and the agent actively moves a camera to find out. What to keep: the model itself, which is persistent and stays with the scene, so later tasks start from what is already known. On RoboTwin 2.0, WorldRUA succeeds in 90.6% of episodes, against 85.0% for the strongest robot-use agent with the same agent model, and takes 37% less time per episode. The gain holds with a weaker open-weights agent model, with which WorldRUA takes 58% fewer environment steps than the same baseline on LIBERO-PRO. Relative to the stronger model, the weaker one doubles the model calls but adds only a tenth more environment steps: its extra trial and error stays in the world model, off the robot. On a real dual-arm robot, the same system completes 8 of 12 trials across three multi-stage tasks without human intervention, against 5 for the best prior robot-use agent, and scene memory makes later tasks in a familiar scene 1.7x faster.
