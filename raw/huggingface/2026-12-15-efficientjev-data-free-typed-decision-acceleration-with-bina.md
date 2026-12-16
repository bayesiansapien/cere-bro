---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.17597
url: https://huggingface.co/papers/2612.17597
arxiv_url: https://arxiv.org/abs/2612.17597
date: 2026-12-15
---

# EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations

Typed decisions have emerged for large language model agents to make frequent decisions efficiently in dynamically changing contexts. This efficiency comes from fast prefill-based option scoring instead of slow generation, but the scoring is largely biased by the option order. Permutation at runtime reduces this bias error by averaging the scores over several option orders (Layouts). However, its computational cost grows in proportion to the number of Layouts, up to K! for K options, so making it efficient yet accurate remains a challenge. We introduce EfficientJev, a novel data-free framework that accelerates typed decisions without post-training or calibration. EfficientJev introduces the Binary Balanced Layout set that largely reduces the order bias with only O(log K) Layouts. We extend this approach with cross-Layout KV reuse, which approximates the given Layout set from a few exact Layouts, and propose permutation-aware sparse inference, both of which further reduce latency for any given Layout set. Across 16 models and 18 benchmarks, EfficientJev achieves higher accuracy than prior works at 1.3 to 3.8x lower latency and matches or exceeds reasoning on most models at 8.5 to 156x lower latency.
