---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.121450+00:00
arxiv_id: 2612.01618
url: https://huggingface.co/papers/2612.01618
arxiv_url: https://arxiv.org/abs/2612.01618
date: 2026-12-03
---

# WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation

We present WeGen2, a native unified foundation model for multimodal creation with text, images, and their involving context. To address complex creation scenarios in practice, we systematically design WeGen2 with flexible model structure and concise training paradigm. First, we develop an Asymmetrical Mixture-of-Transformer (A-MoT), which unifies understanding and generation in a native pixel-space architecture. For the first time to our best knowledge, it tails attention residuals transformer into MoT, via asymmetrical attention and expert design for understanding and generation branches respectively. Such distinct adaptation integrate power from both model structures, allowing our WeGen2 to alleviate task conflict as well as lift model capacity for complex creation. Second, we introduce a Progressive Heterogeneous Training (PHT) paradigm, which optimizes A-MoT with heterogeneous task types and progressive visual resolutions via compositional training stages of alignment and creation. Such multi-granular optimization effectively boost our WeGen2 for diversified creation. With 61B total / 7B activated parameters, our WeGen2 achieves the top-tier performance on 11 generation/editing benchmarks, and shows elaborate creation capacity on various challenging commercial applications.
