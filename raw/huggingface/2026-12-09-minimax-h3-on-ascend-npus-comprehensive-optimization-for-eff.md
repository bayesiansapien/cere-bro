---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.09934
url: https://huggingface.co/papers/2612.09934
arxiv_url: https://arxiv.org/abs/2612.09934
date: 2026-12-09
---

# MiniMax-H3 on Ascend NPUs: Comprehensive Optimization for Efficient Deployment

We propose Ascend-H3, a full-stack acceleration framework for MiniMax-H3 on NPU, involving sparse kernel designs, generation pipelines, parallelism strategies, etc. First, Video Sparse Attention (VSA) accelerates attention on GPU through dynamic block selection, but its GPU-oriented tiling yields scattered KV accesses and fragmented tiles on Ascend NPUs, limiting Cube utilization. To address these drawbacks, we redesign the VSA kernel to process selected KV blocks in groups and pack fragmented blocks into dense tiles suited to the NPU's Cube units. Second, we identify a trade-off in conventional coarse-to-fine generation: mild refinement can preserve the draft's layout while failing to recover fine structures that native high-resolution generation can produce, whereas stronger refinement can disrupt the original composition. We argue that a self-contained coarse layout is necessary for the refinement stage to recover high-resolution detail with only fine-grained corrections. To bring the best of both worlds, we therefore propose (1) cross-resolution distribution-matching distillation to improve coarse layouts under the guidance of a native high-resolution teacher, and (2) a Bezier-inspired refinement mechanism that restores fine details while preserving the draft's composition. Moreover, we improve inference efficiency through device-count-aware communication scheduling, layer pruning, quantization, and AdaLN precomputation. Experiments on a single Ascend 910B NPU show that Ascend-H3 achieves 24.7x and 66.3x speedups over MiniMax-H3 for 124- and 345-frame videos, respectively. Ascend-H3 also runs on a Huawei smartphone NPU and outperforms recent state-of-the-art baselines in generation quality.
