---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45377
url: https://huggingface.co/papers/2612.45377
arxiv_url: https://arxiv.org/abs/2612.45377
date: 2026-12-30
---

# PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents

Enabling robots to perform long-horizon manipulation requires combining high-level visual-language reasoning with low-level control. End-to-end policies, i.e., vision-language-action models (VLAs) and world-action models (WAMs), entangle 3D geometry and kinematics inside their weights and degrade under spatial perturbations. Frontier-model agents incur high API costs and latency. Compact vision-language model (VLM) agents rely on external SAM 3 detectors and auxiliary VLAs, or discretize outputs into coarse step tokens. We introduce PodeRUA, a robot-use agent (RUA) built on code at every stage. Its 2B VLM, PodeRUA-2B, runs without external detectors or frontier models. The agent acts in code: Every turn, PodeRUA-2B writes a Python cell that predicts 2D positions in the camera image and 3D offsets as arguments to harness primitives. The harness has 9 primitives in three modules (state manager, 3D vision solver, and motion controller). It deprojects 2D positions to 3D points, switches between global and wrist cameras, and keeps the code history across turns. Code also writes its training data: Code engines, one per task cluster, convert offline simulator rollouts into multi-turn Python cells without frontier-model calls. Code further accelerates inference: A smaller vocabulary, 8-bit quantization, and code-template-based speculative decoding reduce per-turn latency from 1.17 s to 0.22 s on a single GPU without sacrificing success rate. As a result, a successful episode requires less model inference time (0.6 s) than VLAs such as π_{0.5} (4.1 s). Across 82 tasks, PodeRUA-2B reaches 90.2% success on LIBERO and retains 58.7% on the perturbed LIBERO-PRO suites, where the compared end-to-end policies retain at most 50.0%. On bimanual RoboDojo, it reaches 30.1%, ahead of π_{0.5} (6.9%). On a real Franka arm, it succeeds in 84.4% of trials over three tasks.
