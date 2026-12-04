---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.128175+00:00
arxiv_id: 2612.04204
url: https://huggingface.co/papers/2612.04204
arxiv_url: https://arxiv.org/abs/2612.04204
date: 2026-12-03
---

# CORO-V: Consistent Orientations of Multiple Objects in Video

The orientations of objects in a video are not independent: the surrounding scene and the other objects provide cues about an object's orientation, and the way it changes over time provides another. Current orientation foundation models use neither cue: they estimate each object from a crop and relate at most two of its views. We introduce CORO-V (Consistent ORientations of Objects in Video), a model for multi-object orientation estimation in video that exploits both cues. Given object boxes and tracks, CORO-V decodes all objects of a frame from one shared encoding and learns to infer each object from the rest of the scene. It also predicts how each object rotates between frames, supervised by aligning its 3D points. It then selects, along each track, the orientations that agree with these rotations. To train CORO-V, we build CORO-58K, which brings existing datasets and new synthetic multi-object videos under one semantic convention, with 33.3M annotations over 58.3K videos and 862 classes. To evaluate it, we introduce CORO-Bench, comprising 2,154 real videos from nine datasets, with consistency metrics that score orientation and its change over time jointly. On CORO-Bench, CORO-V achieves state-of-the-art results, reducing the consistent median error by 11.6^circ and increasing consistent accuracy by 17.1 points over the best baselines trained on the same data. It runs an order of magnitude faster than prior orientation models on frames with many objects. CORO-V is also useful for downstream tasks: given as text, its orientations improve the spatial reasoning of three frozen vision-language models by 11.5 points on average over Orient Anything V2 cues. Project page: https://coro-v.github.io
