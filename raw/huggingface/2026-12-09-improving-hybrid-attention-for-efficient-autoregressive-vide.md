---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13428
url: https://huggingface.co/papers/2612.13428
arxiv_url: https://arxiv.org/abs/2612.13428
date: 2026-12-09
---

# Improving Hybrid Attention for Efficient Autoregressive Video Generation

Hybrid attention bounds the growing key-value cache in autoregressive video generation, yet adapting pretrained models without training from scratch hinges on two challenges: (i) aligning compact memory updates with chunk-wise generation, and (ii) selecting which layers to replace without compounding errors across depth. We propose Video Hybrid Attention (VHA), which pairs an overlapping local softmax window with joint multi-frame memory updates. Rather than updating memory frame by frame, VHA constrains a shared-prior state jointly across correlated outgoing frames via a single linear solve, removing sequential write-order dependence while preserving temporal position. To select replacement layers under an exact budget, we introduce Discrete Layer Selection (DLS), which optimizes discrete layer sets through full-network feature alignment to capture cross-layer interactions rather than scoring layers in isolation. Combined with three-stage distillation, VHA and DLS preserve teacher quality at 50\% replacement on VBench Short and Long, while a nominal 75\% budget achieves a 2.14times speedup and 51.7\% peak memory reduction at 921 frames alongside a 4.19times faster layer selection.
