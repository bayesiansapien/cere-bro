---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46070
url: https://huggingface.co/papers/2612.46070
arxiv_url: https://arxiv.org/abs/2612.46070
date: 2026-12-30
---

# TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models

Tabular foundation models (TFMs) enable in-context learning to rank, but their limited context windows hinder applications in large-scale search and recommendation. Per-query retrieval preserves local relevance but repeatedly encodes overlapping historical data, whereas a single shared context sacrifices query specificity. To address this trade-off, we propose TFM-Rank, which combines three components: (i) Adaptive Query Clustering to group historical queries with similar candidate features, (ii) Anchored Compression to construct compact, reusable contexts that preserve within-query relevance contrasts, and (iii) a Shared Ranking Adapter trained on pairwise preferences to refine the frozen TFM's predictions. We also introduce TFM-Rank Lite, a training-free variant that omits the adapter and substantially reduces offline preparation costs. Across eight search and recommendation benchmarks and seven context budgets, TFM-Rank ranks first among 28 configurations with a mean NDCG@10 of 0.7167, while TFM-Rank Lite reaches 0.7082 NDCG@10 at much higher efficiency, placing both variants on the accuracy-time Pareto frontier. With TabPFN-3.5, TFM-Rank and TFM-Rank Lite rank 160 queries 7.3x and 48.7x faster than per-query retrieval, respectively.
