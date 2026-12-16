---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.21959
url: https://huggingface.co/papers/2612.21959
arxiv_url: https://arxiv.org/abs/2612.21959
date: 2026-12-15
---

# Auditing Rank-Based Evaluation with Finite Reference Banks

When spatial support is sparse, a rank test can lose precisely the cases a calibrated alternative would reject. We audit an earthquake test that fits and scores the same simulated catalogs and drops observed events outside their support. With 10,000 reference catalogs per day in California, the test returned no verdict for 11 of 980 simulated targets. It passed 874 cases and leave-one-out passed 876, with 64 reversals among the 969 valid pairs. On identical draws from a neural point process, refining the grid raised invalidity from 1 to 250 of 3,988 targets. These 250 accounted for 207 of 216 leave-one-out rejections under the null. We derive a condition placing unsupported catalogs in the lowest ranks, a proportional limit and a support diagnostic for exchangeable catalogs. In anomaly detection and posterior inference, we use the same rank symmetry criterion to isolate effects of fitting, query composition and input standardization. We release code and panels for auditing coverage and paired decisions.
