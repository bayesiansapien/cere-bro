---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.28817
url: https://huggingface.co/papers/2612.28817
arxiv_url: https://arxiv.org/abs/2612.28817
date: 2026-12-18
---

# ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments

How well can agents execute tasks from abstract goals through visual interaction in 3D environments? We introduce ARC-AGI-3D, a physics-based benchmark spanning 12 scenes, five domains, and 48 tasks (L1-L4) along two complementary axes: two levels of instruction abstraction and two levels of robot control. Each task pairs a standard and an abstract prompt under matched starts and predicates (96 variants), probing rule discovery, planning, memory, and emergencies. Along the control axis, the High-Level track pairs dual views, discrete navigation, and pose-conditioned interact under an energy budget to isolate cognitive decision-making, whereas the Native track provides a standardized open interface exposing base, joint, gripper, and sensor control across five simulated robots under contact-rich physics. In High-Level evaluations across ten configurations and 20 humans, the top agent solves 45.8% of independent variants (44/96) versus 88.1% for humans (846/960); visual exploration narrows the initial abstraction gap yet leaves execution loss for stronger agents, transfer varies across harnesses, and emergencies remain largely unsolved (4/240). For the Native track, privileged-state replay on Quanta X1 Pro/G confirms 48/48 fixed-start task solvability, stability, and deformable-mesh soundness, leaving autonomous visuomotor benchmarking as an open track.
