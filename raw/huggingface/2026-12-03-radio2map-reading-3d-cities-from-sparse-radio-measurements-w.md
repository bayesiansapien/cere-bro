---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.131086+00:00
arxiv_id: 2612.03464
url: https://huggingface.co/papers/2612.03464
arxiv_url: https://arxiv.org/abs/2612.03464
date: 2026-12-03
---

# Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor

Mapping the buildings of a city from radio measurements is a long-standing goal in wireless sensing. A receiver driven along a few streets records the power of a transmitter, but recovering 3D geometry from such sparse readings is ill-posed, since many different cities fit the same measurements. Most existing methods reduce this ambiguity by relying on known building footprints, small areas or binary layouts. This leads us to ask whether image editors can use their prior on urban scenes to narrow down the cities that fit the measurements. We introduce Radio2Map, which fine-tunes an image editor with open weights through low-rank adapters. Radio2Map turns the power along a few drives into samples of the 3D city at the scale of 16 m blocks. To test it, we build Radio2Map-Bench, which spans 50 cities on five continents, 39 of them test-only. We re-simulate each predicted city with a ray tracer to compare its power with ray-traced power on unseen streets. In distribution, in held-out cities and in new cities, Radio2Map closes 41%, 46% and 35% of the power gap between an empty tile and the true city, against 11%, 33% and 14% for the strongest task-specific network. Its building heights are also more accurate: the continuous ranked probability score (CRPS) on 16 m blocks is 2.34, 4.86 and 2.75 m, against 2.77, 5.27 and 3.08 m. At the same training budget, it matches the power on unseen streets 7.4 dB more closely than the same model given only the measurement locations (6.2 dB in held-out cities). The gain persists under a simulator with diffraction. We will release the model, the benchmark, the simulator settings and the evaluation code.
