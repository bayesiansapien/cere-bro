---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.40954
url: https://huggingface.co/papers/2612.40954
arxiv_url: https://arxiv.org/abs/2612.40954
date: 2026-12-25
---

# From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf

Embodied AI policies are increasingly capable, but their growing computational demands strain robots' limited onboard compute and energy budgets. Improving efficiency requires a systematic understanding of execution costs and bottlenecks. Yet existing evaluations (1) lack comparable measurement, (2) overlook co-execution interference between high-level policies and low-level control, and (3) often use inference metrics as a proxy for task-level efficiency. As a result, published efficiency numbers are hard to compare and hide control delays and task costs. We present EmbodiedPerf, a benchmark suite and methodology for comparable, interference-aware, and task-grounded efficiency evaluation. It covers manipulation, whole-body control, and co-execution across diverse task suites, runtimes, and server and edge platforms. Its unified contract standardizes inference- and task-level latency and energy measurements alongside task outcomes. Characterizing these workloads reveals insights that guide two applications: a performance model linking operator- and inference-level costs to task efficiency, and Policy Backbone, a runtime that coordinates policies on a shared GPU. Given measured call and action counts, the model captures the effects of four optimizations with task-latency and energy errors within 11.2% and 3.1%. Relative to uncoordinated co-execution on the same backends, Policy Backbone reduces control P99 response time by up to 5.8times on Jetson Thor, 3.0times on H100, and 2.8times on Jetson Orin, and raises a humanoid controller's landing success in closed-loop simulation from 28 to 47 of 50 trials. Together, EmbodiedPerf and its applications provide a common basis for measuring, understanding, and improving the efficiency of embodied AI systems. Project page: https://wan-research-group.github.io/EmbodiedPerf/.
