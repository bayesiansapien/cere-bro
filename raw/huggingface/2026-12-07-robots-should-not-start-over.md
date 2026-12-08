---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.041293+00:00
arxiv_id: 2612.05284
url: https://huggingface.co/papers/2612.05284
arxiv_url: https://arxiv.org/abs/2612.05284
date: 2026-12-07
---

# Robots Should Not Start Over

A new task episode is not always a new problem. Past attempts may already hold the key to the robot's next success. Successes offer strategies to build on; failures, lessons to carry forward. Carrying these experiences into similar tasks lets the robot build on what came before, instead of starting over. We present SnowBall, a framework that turns past robot executions into reusable experience for a frozen vision-language model (VLM). A memory agent first turns execution records into conditional cases and reusable knowledge, supplying the VLM with applicability conditions and supporting evidence. Using this context, the VLM determines how past experience applies to the current scene and takes new measurements where needed to adapt its actions. Feedback from these actions then informs the memory agent's revisions, closing a recursive loop in which experience guides execution and execution refines experience. Evaluations in simulation and on real robots demonstrate the value of carrying experience forward: SnowBall achieves an average success rate of 56.50% on RoboDojo, while fixed libraries raise task-averaged success on held-out settings from 27.3% to 35.5%. Further evaluations show fewer control decisions in later successful Franka trials and reuse across tasks and embodiments. Together, these results show why robots should not start over with every new task.
