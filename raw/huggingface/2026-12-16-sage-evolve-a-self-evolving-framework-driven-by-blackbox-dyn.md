---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24800
url: https://huggingface.co/papers/2612.24800
arxiv_url: https://arxiv.org/abs/2612.24800
date: 2026-12-16
---

# Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation

Sustaining self-evolving post-training hinges less on training execution than on whether evaluation continuously surfaces genuine capability gaps, as static, exposed benchmarks saturate quickly and invite overfitting or rubric gaming. We present  1.0, an open-source framework built on a dual-loop architecture that pairs model optimization with dynamic capability observation. While observation continuously steers training priorities, its evaluation component, Sage Atlas, evolves independently of training feedback to prevent leakage and gaming. Specifically, Sage Atlas shifts evaluation from fixed tests to dynamic item banks, from single benchmarks to capability matrices, and from white-box exposure to black-box isolation, backed by causal consistency checks, fixed anchors, and versioned archival. On the execution side,  turns diagnostics into iterative updates via experiment-tree memory, strict data gates, and cross-round skill distillation. Applied to a 35B-parameter MoE model (3B active), Sage-Evolve-35B-A3B outperforms multi-generation baselines, with gains transferring strongly to public benchmarks---reaching 97.8 on RULER 128K, 95.8 on MRCR v2 256K, and 84.2 on IFBench.
