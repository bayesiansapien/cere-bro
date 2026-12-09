---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.00957
url: https://huggingface.co/papers/2612.00957
arxiv_url: https://arxiv.org/abs/2612.00957
date: 2026-12-08
---

# RoboSimReady: Can Coding Agents Construct Simulation from Real Observation for Robot Interaction?

Simulation is a proving ground for robot learning and evaluation, yet building high-fidelity simulated worlds still demands costly manual effort. Despite rapid gains in coding agents, it remains unclear whether they can turn real observations into physically valid environments where robots can reliably act. To address this gap, we introduce RoboSimReady, a benchmark for Simulation-Ready Real2Sim, spanning three tracks in two simulation engines: Scene Real2Sim, Object Real2Sim and Demonstration Real2Sim. Given a room video, object references or a robot demonstration, an agent builds native simulator assets, which we evaluate for loading, stability under contact and robot interaction. We develop a reusable test protocol that turns simulation readiness into explicit, executable requirements and identifies defects that prevent robot use. It combines deterministic physical checks with robot tests of articulation, grasping and demonstration replay, while measuring reconstruction fidelity separately. Known-good assets and deliberately broken counterparts test whether the evaluator accepts functioning simulations and detects specific defects. Across six coding agents evaluated on all items, the highest composite score is 43 out of 100. Our analysis shows that agents fail at different readiness checks, from loading and physics failures to inconsistent object manifests, and that robots can rarely operate the rooms agents build. By making readiness requirements explicit and identifying where assets fail, RoboSimReady provides a testbed for developing coding agents that construct simulations robots can use.
