---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.772108+00:00
arxiv_id: 2611.35672
url: https://huggingface.co/papers/2611.35672
arxiv_url: https://arxiv.org/abs/2611.35672
date: 2026-12-01
---

# You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion

Adapting a deployed retrieval encoder can improve domain quality while degrading general retrieval and making existing corpus embeddings incompatible. We introduce Complementary Subspace Expansion (CoSE), which preserves the frozen encoder's output and appends a complementary channel trained with both blended and standalone retrieval losses. An inference-time blending weight controls the domain--general trade-off, with a frozen endpoint that preserves every legacy score. Across four domains and three seeds, CoSE trains 6.4M parameters and keeps all reported general benchmark means across three training seeds within 4.8 percentage points of Frozen at equal channel weighting, while validation-selected weights improve domain retrieval over Frozen. Complementary-channel truncation and partial branching provide storage and encoding-cost trade-offs. Serving benchmarks and comparisons with two-table alternatives characterize the deployment trade-off: CoSE retains an auditable legacy-score endpoint within one expanded representation, at the cost of additional compute and corpus backfill.
