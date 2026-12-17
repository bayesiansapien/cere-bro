---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.15111
url: https://huggingface.co/papers/2612.15111
arxiv_url: https://arxiv.org/abs/2612.15111
date: 2026-12-16
---

# AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots

Robot learning for machines operating in complex physical environments requires simulation of coupled dynamics, contact, and material deformation. Integrating such models into learning environments, however, demands expertise in both computational physics and robotics. AGX Cave is a framework that connects physics-based simulation with configurable robot-learning environments. Built on AGX Dynamics and OpenPLX, it separates reusable physical models and robot assets from scene composition, task definitions, and learning workflows. The framework supports articulated machines interacting with objects and deformable terrain, as illustrated through RL and imitation learning in applications ranging from robotic manipulation and locomotion to forestry, space robotics, and excavation. In simulation, excavation experiments show how soil properties affect learned bucket-filling behaviour and rock-capturing success. For repeated truck loading, a high-level policy selects among independently trained RL policies to solve a long-horizon task in which each scoop reshapes the pile for the next. For humanoid locomotion, training on yielding ground produces a gait better adapted to changes in support as the foot deforms the ground. AGX Cave thus provides a common framework for investigating robot learning in settings where physical interactions are central to the task.
  AGX Cave is open source on GitHub: https://github.com/Algoryx/agxcave
