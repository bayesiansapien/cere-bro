---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.128496+00:00
arxiv_id: 2612.04174
url: https://huggingface.co/papers/2612.04174
arxiv_url: https://arxiv.org/abs/2612.04174
date: 2026-12-03
---

# Fast and Adaptive Visual Memory for Video and World Models

We present CodecMem, a fast (100+ fps) and adaptive codec for long-context video and world models. We introduce the first motion-compensated tubelet codec designed for generative video models: to encode an observation, it warps its own reconstruction of the previous frame with estimated flow and stores additional multi-scale tubelets only where this warping fails. We condition video models on this codec memory, which spans the whole history, in place of dense attention over every token of every past frame. On our benchmark that jointly tests retrieval, tracking, and spatial memory with up to 60 s of context, CodecMem ranks first among 12 compressed-memory baselines with 18times fewer inference FLOPs than dense attention, surpassing it on tracking beyond the training length. It also learns the best long-context policy among world action models (WAMs) on RoboMME, enables in-context learning over multiple trials, and preserves subject consistency better than dense attention in long video generation at lower cost.
