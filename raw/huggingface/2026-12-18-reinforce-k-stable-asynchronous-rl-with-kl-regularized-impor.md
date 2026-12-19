---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.27713
url: https://huggingface.co/papers/2612.27713
arxiv_url: https://arxiv.org/abs/2612.27713
date: 2026-12-18
---

# REINFORCE-K: Stable Asynchronous RL with KL-Regularized Importance Sampling

Asynchronous reinforcement learning (RL) lets a language model keep learning while its rollouts are still being generated, at the price of a mismatch: the rollout engine and the learner assign different probabilities to the same token, because the engine's weights are older (weight lag) and its numerical kernels differ (kernel mismatch). Common corrections such as masks and clipping buy stability by giving up exactness, while trainer-inference invariance (TII) keeps importance sampling (IS) exact by engineering the kernel mismatch away, which is hard even with a coding agent and leaves weight lag untouched. We propose REINFORCE-K, a much simpler method: it keeps unclipped IS and adds one loss term, a forward-KL penalty that keeps the learner close to the probabilities the engine recorded, whichever source the mismatch comes from. The penalty targets what makes IS unstable: we prove that, for bounded ratios, it bounds the variance of the importance weights, while the reward update of each token stays unbiased. On long-horizon tool-calling agents in real software environments, a far harder task than reasoning, REINFORCE-K gives the best held-out result on a 35B mixture-of-experts model, and it keeps a weaker, dense 9B model training where a sample mask collapses. In a controlled comparison on a reasoning task, with no kernel engineering, it trains as stably and as accurately as IS with TII where token caps and masks collapse and a sample mask degrades, and it remains stable at larger policy lags.
