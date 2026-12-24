---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.37516
url: https://huggingface.co/papers/2612.37516
arxiv_url: https://arxiv.org/abs/2612.37516
date: 2026-12-23
---

# RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents

Robot-Use Agents (RUAs) pair a foundation model with a software harness of code, skills, and memory, enabling iterative self-improvement through physical trial and error. Existing robotics benchmarks mainly compare models under one fixed harness or examine self-improvement within a single system, leaving open how competing harnesses transfer beyond their practice environments. We introduce RUA-Arena, a harness-centric benchmark for embodied recursive self-improvement that compares seven harnesses on three base models across four robots and eight indoor scenes, totaling 4,410 evaluation episodes drawn from 539 verified instances. Under a Practice rightarrow Freeze rightarrow Transfer protocol, six adaptive harnesses and a zero-shot baseline are evaluated across five targeted shifts in scene, object, task rule, instruction, and embodiment, plus a compositional split, under RGB-only observation and isolated verification. Our evaluations show that self-improvement transfers strongly on capable base models, where the best adaptive harness reaches 68.9% held-out success, but stalls on weaker ones. The leading harness also shifts across base models and under wall-clock time constraints. The project page and leaderboard are available at https://xwzhang221.github.io/RUA-Arena/.
