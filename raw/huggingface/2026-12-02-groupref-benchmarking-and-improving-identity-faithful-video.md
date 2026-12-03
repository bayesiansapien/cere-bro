---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.41197
url: https://huggingface.co/papers/2611.41197
arxiv_url: https://arxiv.org/abs/2611.41197
date: 2026-12-02
---

# GroupRef: Benchmarking and Improving Identity-Faithful Video Generation with Multi-Person References

Multi-person reference-to-video generation requires preserving individual identities while assigning actions to the corresponding people. Existing benchmarks often provide limited coverage of larger groups and allow textual appearance descriptions, making it difficult to distinguish whether models derive identity cues from text or visual references. To address these gaps, we introduce GroupRefBench, a benchmark featuring 3--10 distinct people per sample with appearance-free indexed instructions and an identity-grounded protocol for decoupled evaluation. Benchmarking 20 models on GroupRefBench reveals clear scaling bottlenecks in identity preservation and person-specific action following. To support model training, we also construct GroupRef100K, a large-scale dataset pairing diverse reference images with appearance-free indexed action instructions. Based on GroupRef100K, we train GroupRef with shared learnable anchors between image-index text tokens and corresponding reference-image tokens. Experiments on GroupRefBench and OpenS2V-Eval show that GroupRef achieves promising results in identity preservation and overall score, demonstrating the potential of GroupRef100K for training multi-person reference-to-video models.
