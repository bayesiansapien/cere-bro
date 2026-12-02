---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.763368+00:00
arxiv_id: 2611.36564
url: https://huggingface.co/papers/2611.36564
arxiv_url: https://arxiv.org/abs/2611.36564
date: 2026-12-01
---

# LEAP: Lean as Policy for Verifiable Robot Control

A manipulation task such as picking up a mug admits many valid actions: the mug can be grasped by its handle or its rim and lifted along countless paths. Yet vision-language-action models, Code-as-Policies and human teleoperation each generate a single action whose validity is found only by running it on the robot. We argue for the opposite order: first define all valid actions, then choose one. We introduce LEAP (Lean-as-Policy), in which a language-model agent writes the feasible set of a task as a Lean 4 action family over a shared library of physical laws, separating goal, physics and embodiment constraints from user preferences. An objective selects one member of the set, which is checked against the same specification before the robot moves, using exact interval arithmetic and, optionally, the Lean kernel; the check covers only what the family states. Lean thus serves as a unified representation of actions. We instantiate it in LEAP-Harness, which writes feasible actions in Lean from observations and an instruction, then samples verified joint commands. We validate its effectiveness on RoboDojo, RoboCasa365, and LIBERO-Pro.
