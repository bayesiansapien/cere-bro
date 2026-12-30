---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44332
url: https://huggingface.co/papers/2612.44332
arxiv_url: https://arxiv.org/abs/2612.44332
date: 2026-12-29
---

# C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration

Cross-architecture kernel migration requires both functional correctness and high performance. Adapting to architectural differences often involves repeated profiling, optimization, and validation on target hardware, a feedback-driven process we call Continuous Kernel Evolution. Autonomous coding agents offer a promising path to automating it. Continually refining optimization strategies from hardware feedback under time constraints is a hallmark of intelligence in coding agents, and with objectively measurable migration time, correctness, and speed, continuous kernel evolution provides a natural testbed for assessing this capability. Migrating kernels from NVIDIA GPUs to Huawei's Ascend 910B3 NPUs exemplifies this challenge: moving from NVIDIA's unified SIMT execution model to the Da Vinci architecture's decoupled matrix and vector pipelines, explicit on-chip memory management, and cross-pipeline synchronization requires deep algorithmic re-engineering rather than syntactic translation. To evaluate agents in this setting, we introduce C2A-Kernel-Bench, a benchmark of 115 real-world tasks in which agents start from upstream CUDA or Triton source code, migrating and optimizing kernels on one or multiple Ascend 910B3 NPUs under a fixed wall-clock budget. Evaluating ten frontier models, we find that the four highest-scoring agents reach a first passing implementation in a median of just 10-23% of the budget, and subsequently achieve 2.41x-4.05x geometric-mean speedups over that initial implementation on the tasks they ultimately pass. Yet even among these leading agents with similarly high pass rates (91-97%), final kernel performance varies widely. These findings show that functional correctness is only the starting point: truly capable migration agents must sustain feedback-driven, hardware-aware optimization throughout the remaining budget.
