---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10857
url: https://huggingface.co/papers/2612.10857
arxiv_url: https://arxiv.org/abs/2612.10857
date: 2026-12-08
---

# Proximal Actor-Critic

Credit assignment drives sample efficiency in reinforcement learning (RL), especially as large language model (LLM) RL shifts toward long-horizon, multi-turn tool use. Although actor-critic methods address credit assignment via a learned value model, critics are largely abandoned in LLM RL because they are difficult to train reliably and rarely justify their cost. We revisit value modeling and identify two root causes of critic failure: a) squared-error regression conflicts with cross-entropy pretraining, failing to leverage pretrained representations, and b) under proximal policy updates, small value drift is buried in large return variance, corrupting the critic online. To address both, we propose Proximal Actor-Critic (PAC), which pairs a pretraining-aligned binary cross-entropy objective with proximal online critic regularization. This regularization reduces in closed form to value-space smoothing, suppressing return noise without letting estimation errors compound. Changing only a few lines of code at zero overhead over PPO, PAC scales critics reliably from 0.6B to 32B, tracks the evolving policy online, and unlocks aggressive bootstrapping. On multi-turn search, PAC accelerates training over GRPO with up to 3.7times higher sample efficiency and 2.4times end-to-end wall-clock speedup. Surprisingly, PAC also learns distinct policy behavior, improving accuracy by +3.3 points in-distribution and +7.4 points zero-shot out-of-distribution while generating 3.1times fewer tokens and 26% fewer tool calls. These gains emerge only when bootstrapping on our pretraining-aligned critic, introducing a favorable bias that we hypothesize stems from pretrained prior regularization against reward misspecification. Our results challenge prevailing skepticism toward value models, unlocking fine-grained credit assignment for efficient and generalizable LLM RL.
