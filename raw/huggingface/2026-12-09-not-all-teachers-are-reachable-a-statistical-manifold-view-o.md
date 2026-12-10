---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11322
url: https://huggingface.co/papers/2612.11322
arxiv_url: https://arxiv.org/abs/2612.11322
date: 2026-12-09
---

# Not All Teachers Are Reachable: A Statistical Manifold View of On-Policy Distillation

On-policy distillation (OPD) offers a compute-efficient method for transferring capabilities from reinforcement learning (RL) teachers. However, it remains unclear whether a student can represent its teacher's output distributions. From a statistical manifold perspective, a teacher is unreachable when its output distributions lie off the student's manifold, which is the set of distributions the student architecture can represent. The same-architecture RL teacher is reachable by construction, and larger same-family teachers are harder to fit. Distilled from its own RL model, Qwen3-1.7B reaches a final top-16 overlap ratio of 0.9816 and a KL divergence of 0.0016. With Qwen3-4B-RL and Qwen3-8B-RL as teachers, its overlap ratio plateaus near 0.75, with final KL of 0.2907 and 0.1665, respectively. Normalized geometric mixtures of pre-RL and RL output distributions remain close to the student's manifold. Across five mixture weights from 0.8 to 1.2, Qwen3-1.7B/4B/8B fit their respective geometric mixture targets with final overlap ratios above 0.94 and KL below 0.01. In multi-teacher OPD, domain-routed distillation yields a closer fit to each domain's RL teacher than unrouted distillation from mixtures of the teachers' output distributions, achieving a mean final overlap ratio of 0.9759 and a mean KL of 0.0036 across math and code. The code is available on https://github.com/Jmh0527/Not-All-Teachers-Are-Reachable.
