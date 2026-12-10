---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11873
url: https://huggingface.co/papers/2612.11873
arxiv_url: https://arxiv.org/abs/2612.11873
date: 2026-12-09
---

# A Survey of Expectation-Maximization Methods for Policy Optimization in Deep Reinforcement Learning

Policy optimization is a central problem in reinforcement learning (RL) for which many approaches have been developed to address convergence, stability, and sample efficiency. Expectation-Maximization (EM) brings a probabilistic perspective on policy optimization, viewing it as maximum-likelihood estimation in a latent-variable model, spanning continuous control and robotics, offline RL, preference-based alignment of large language models, self-training with verifiable rewards, learning in world models, diffusion and flow-matching models. In this view, optimality is introduced as observed evidence, and policy optimization is accomplished by inferring which actions are most likely conditioned on achieving future returns. We survey and unify EM-based methods for policy optimization in deep RL through a framework that we term materialize-then-project. In the canonical E-step, a non-parametric target policy is materialized by reweighting an anchor policy by exponentiated advantages, and in the M-step, a parametric policy is projected onto that target through weighted maximum-likelihood estimation. We organize the surveyed literature according to modifications that methods make to the canonical EM loop's E-step or M-step. In addition, we consolidate the practical implementation techniques, including temperature adaptation, advantage estimation and filtering, and trust-region constraints. Finally, we empirically examine a subset of these techniques and provide diagnostics, code-level optimizations, and reproducible implementations.
