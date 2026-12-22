---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.29448
url: https://huggingface.co/papers/2612.29448
arxiv_url: https://arxiv.org/abs/2612.29448
date: 2026-12-21
---

# RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking

Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires. Existing work bridges the gap through ODE-to-SDE conversion, transforming the deterministic ODE into an equivalent SDE to inject the noise GRPO needs, but the resulting samplers are inefficient and converge slowly. We propose a groupwise policy optimization algorithm that directly learns from the relative ranking among samples drawn from the same prompt. Intuitively, the model is trained to rank: samples favored by the reward model should incur lower flow-matching velocity prediction error, and a cross-entropy between the reward-induced and model-induced ranking distributions over each group provides a smooth, differentiable objective that enforces this. Since the method does not need stochastic policy-gradient rollouts, it preserves the efficient deterministic ODE sampler throughout training, leading to substantially faster convergence. On video generation benchmarks, this approach requires far fewer GPU-hours than SDE-based GRPO baselines while achieving superior performance on both in-domain and out-of-domain metrics.
