---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.11940
url: https://huggingface.co/papers/2612.11940
arxiv_url: https://arxiv.org/abs/2612.11940
date: 2026-12-10
---

# Mind the Floor: How Much of a Temporal Video Benchmark Needs No Video?

Temporal video benchmarks are meant to reward models that watch the video. We show that, to a large degree, they reward two statistics of the annotations instead: how long the annotated moments last, and how evenly event boundaries are spaced. A predictor that never reads a frame (returning the whole video, a fixed window, or a regular grid of boundaries) earns 79% of the best published score on the median of nine main grounding benchmarks (47% across all 15 with a published comparison), is at or above most published video LLMs on six of nine, and ties a strong supervised boundary detector on Avg F1. In our own runs, three of eight open video LLMs score below predicting the whole video on ActivityNet Captions, and in an exploratory control two frontier models are only 3 to 4 points above it, although shuffling their frames costs them 12 to 19. The labels also decide which models rank first. Scored against the original labels and the TimeLens re-annotation of the same videos, open video LLMs are ranked partly differently (Kendall's τ_b = 0.50 for 8 models on ActivityNet Captions, 0.16 for 10 on Charades-STA). On ActivityNet, the pre-registered confirmatory benchmark, removing predicted length adds little (τ_b = 0.57): the re-annotation reorders models, and the reordering is not a length artifact. On Charades-STA, a replication, length accounts for most of the difference (τ_b 0.16 to 0.82), and shrinking the original labels to the re-annotated length reproduces the reordering. On QVHighlights the label sets agree more (τ_b = 0.78), but short of the pre-registered margin. We release floorcheck, which reports content-free floors and length-calibrated scores for any prediction file, the per-query predictions of every model we ran, and a reporting checklist.
