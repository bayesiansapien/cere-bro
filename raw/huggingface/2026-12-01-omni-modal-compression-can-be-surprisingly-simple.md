---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.649601+00:00
arxiv_id: 2611.39519
url: https://huggingface.co/papers/2611.39519
arxiv_url: https://arxiv.org/abs/2611.39519
date: 2026-12-01
---

# Omni-modal Compression can be Surprisingly Simple

Omni-modal large language models (OLLMs) convert audio-visual clips into thousands of tokens, inducing substantial inference overhead. Existing compression methods rely on heuristics such as key-frame selection, cross-modal token pairing, and additional scoring passes within the model. However, these procedures also introduce non-negligible bottlenecks that can hinder or even erase acceleration. We revisit if these techniques are necessary through a series of controlled experiments, finding that handcrafted metrics offer no consistent advantage over simple selection guided by the model's intrinsic attention saliency. These observations motivate Simple Omni Compression (SOC), a training-free framework that allocates token budgets uniformly across time, retains salient and diverse tokens within each frame, and uses attention from question tokens to refine the visual context at the middle layer. We implement SOC with custom Triton kernels and integrate it with vLLM. Across audio-visual question answering, long-form generation, and multi-turn dialogue, SOC outperforms or matches six state-of-the-art compression methods across token retention ratios from 15% to 45%, with particularly strong performance under aggressive compression. SOC also translates reduced computation into practical acceleration, achieving a 1.66x inference speedup on LongShOT with 30B-A3B model at 35% retention, while more elaborate methods can run slower than the uncompressed model. Our code is available at https://github.com/jerryliang24/Simple-Omni-Compression.
