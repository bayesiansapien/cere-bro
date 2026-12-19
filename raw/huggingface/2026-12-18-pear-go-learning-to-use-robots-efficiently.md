---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.29072
url: https://huggingface.co/papers/2612.29072
arxiv_url: https://arxiv.org/abs/2612.29072
date: 2026-12-18
---

# PEAR-Go: Learning to Use Robots Efficiently

Robot-use agents (RUAs) control robots with general-purpose reasoning models. Reinforcement learning with a binary success reward trains them well but at a high cost. We trace this cost to two limitations of the binary reward. It cannot separate failures that nearly succeed from those that make no progress. Nor can it separate successes with brief reasoning from those with long reasoning. To address both limitations, we propose PEAR-Go, an efficient post-training method that improves RUA capabilities while substantially reducing training costs. Specifically, Atomic-Task Training addresses the first limitation by splitting demonstrations into short and verifiable tasks. The Thinking Allowance Reward addresses the second by discounting a success only for thinking beyond a per-turn allowance. At inference, we propose Action-aware Context Dropping to keep the context short by removing the reasoning and images of finished subtasks. On LIBERO, PEAR-Go reduces training costs by over 80% and inference token costs by 78%, while improving success rates from 73.4% to 76.5%. On the zero-shot RoboLab benchmark, it reduces inference token costs by 80% while improving success rates from 20.4% to 26.8%.
