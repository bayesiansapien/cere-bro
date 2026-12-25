---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.37438
url: https://huggingface.co/papers/2612.37438
arxiv_url: https://arxiv.org/abs/2612.37438
date: 2026-12-24
---

# Roll-JEPA: Compressing the World Without Losing Control

Learning compact representations for robot manipulation requires suppressing task-irrelevant variation while preserving information essential for control. We introduce Roll-JEPA, a simple and efficient Joint-Embedding Predictive Architecture for implicit representation compression. Roll-JEPA jointly optimizes two complementary objectives. Future prediction encourages compactness by suppressing unpredictable variations, while action supervision preserves control-relevant information and counteracts representation collapse. This design enables end-to-end training without separate target networks or explicit anti-collapse regularization. Roll-JEPA factorizes future latent prediction into successive updates conditioned on short blocks of expert actions. We establish conditions under which a constant encoder is suboptimal and bound the fraction of feature variance attributable to appearance changes. We evaluate Roll-JEPA on five simulation benchmarks and two real-world tasks. With 20M parameters at inference, Roll-JEPA achieves 96.7\% success across 40 LIBERO tasks after two hours of training on one RTX~5090. It also achieves 64.3\% on DexJoCo and 86.3\%/83.7\% on RoboTwin~2.0. On LIBERO, future prediction reduces the effective rank of the feature covariance by 79\% while improving success by 4.17 percentage points. Using only the top 32 of 384 principal components, the policy succeeds in 113 of 120 trials. These findings suggest that small robot policies can achieve competitive performance with compact representations of the world.
  Homepage: https://teee000.github.io/Roll-JEPA/{https://teee000.github.io/Roll-JEPA/} \quad Code: https://github.com/teee000/Roll-JEPA/{https://github.com/teee000/Roll-JEPA}
