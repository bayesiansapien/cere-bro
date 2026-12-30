---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.43785
url: https://huggingface.co/papers/2612.43785
arxiv_url: https://arxiv.org/abs/2612.43785
date: 2026-12-30
---

# Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation

Evaluating large language models (LLMs) involves both response stochasticity and high repeated-sampling costs, making variance reduction under a fixed budget a practical challenge. A common approach is Neyman allocation and its variants, which assign more samples to high-variance items. However, these methods rely on initial exploratory sampling to estimate per-item variances, which is often inaccurate under tight budgets; meanwhile, maintaining unbiasedness under conventional weighting schemes easily leads to uneven within-item weights. To address these issues, we propose Multi-Model Neyman Allocation (MMNA), an IRT-based three-stage Neyman allocation method. By jointly modeling items and models, MMNA improves variance estimation accuracy and introduces a dynamic weighting strategy that mitigates within-item weight imbalance while strictly preserving unbiasedness. Across multiple models and benchmarks under a tight budget of 8 samples per item, MMNA reduces mean squared error (MSE) on average by over 10% compared to the strongest baseline and by about 20% compared to uniform sampling in both warm-start and cold-start settings.
