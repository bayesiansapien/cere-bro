---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.42338
url: https://huggingface.co/papers/2612.42338
arxiv_url: https://arxiv.org/abs/2612.42338
date: 2026-12-29
---

# Code2World2Action: Code-Guided World Action Models

World action models (WAMs) control robots by predicting a video of how a manipulation task will unfold and acting on this prediction. To generate this video, the model must infer a feasible sequence of robot motions from a language instruction. Errors in the predicted motion can then propagate to the robot's actions. Recent methods guide the prediction with a human video of the task, but the WAM must still adapt the shown motion to the robot's embodiment and current scene. We instead follow a Code2World2Action pipeline, in which a coding agent solves the task in code and in a simulated world before the robot acts. This brings test-time reasoning and physics-based verification to the WAM. Our method, Coding-WAM, builds a physics twin of the current scene from a single RGB-D image. The agent translates the instruction into a program and revises it in the twin until the simulated robot completes the task. We render the successful rollout from the robot's viewpoint as a twin video, which the WAM follows in closed loop using live observations. The twin video thus carries a plan tested in code to the WAM's learned control, so the same policy handles unseen tasks and layouts without new human videos. Across seven unseen RoboTwin 2.0 tasks, the same WAM achieves a mean success rate of 61.6% with twin videos and 54.6% with human videos when fine-tuned on the same robot episodes. On a real robot, Coding-WAM places a previously unseen can at the specified target in 24 of 30 trials across novel layouts.
