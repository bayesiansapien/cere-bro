---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.36522
url: https://huggingface.co/papers/2612.36522
arxiv_url: https://arxiv.org/abs/2612.36522
date: 2026-12-23
---

# Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation

On-policy distillation (OPD) has attracted wide attention in large language model post-training, particularly in industry, where multi-teacher on-policy distillation (MOPD) consolidates domain-specialized teachers into one student. However, academic research lags behind industrial practice. Most OPD studies consider only single-teacher settings, and even the few MOPD studies use differing teachers, data mixtures, and protocols. Costly specialist-teacher training and multi-domain rollouts further motivate a shared basis for comparison. To bridge this gap, we benchmark 10 representative methods across six domains and three model sizes, covering standard OPD baselines, single-teacher OPD methods applied to MOPD, and dedicated MOPD methods. Our study spans 14 benchmarks and 450 checkpoint evaluations, totaling 12,915.4 recorded TPU-hours. Our evaluation yields three main findings. First, basic MOPD with standard OPD objectives already approaches the teacher composite reference, leaving limited room to improve final accuracy. Second, similar final scores mask substantial differences in convergence speed, training stability, and multi-teacher compute cost. Third, near-identical single-turn performance contrasts with sharp divergence and severe degradation on multi-turn agentic tasks. We will release all code, specialist teacher models, and evaluation pipelines, and hope this unified platform helps researchers focus more on practical MOPD beyond single-teacher settings.
