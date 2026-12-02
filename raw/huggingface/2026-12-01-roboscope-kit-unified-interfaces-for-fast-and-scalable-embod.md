---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.772798+00:00
arxiv_id: 2611.03850
url: https://huggingface.co/papers/2611.03850
arxiv_url: https://arxiv.org/abs/2611.03850
date: 2026-12-01
---

# RoboScope Kit: Unified Interfaces for Fast and Scalable Embodied-AI Evaluation

Evaluating embodied-AI policies in closed loop across simulation benchmarks such as LIBERO and RoboTwin requires repeated integration, as each benchmark defines its own evaluator, observation layout, and action convention. Evaluation can also be slow: with a StarVLA checkpoint, the 5,000 episodes of RoboTwin Easy take 17.5 hours on four RTX PRO 5000 GPUs. Profiling the official StarVLA evaluators identifies two bottlenecks: alternating between one simulator and inference leaves the GPU at only 14.3% average utilization on LIBERO-Long, while rendering at every control step on RoboTwin means an action-chunk policy reads only one of every 16 rendered observations. We present RoboScope Kit, an evaluation toolkit that integrates each model and benchmark once through a unified interface, keeping each benchmark's native evaluator and scoring, and accelerates evaluation through two mechanisms. (1) Scheduling: simulator workers and policy replicas scale independently, with autotuning sizing both pools to each workload and host. (2) Runtime optimization: the simulation runtime skips unconsumed simulation and rendering work without changing the policy's inputs or outcomes. On a single RTX 4090, RoboScope Kit runs LIBERO-Long 6.2times faster and 500 RoboTwin Easy episodes 13.2times faster than StarVLA, and 2.1-7.3times faster than RLinf and vla-eval. Scaling to four RTX PRO 5000 GPUs, it evaluates all 5,000 RoboTwin Easy episodes in 66 minutes (15.8times faster). LIBERO-Long success rates stay within 0.3 percentage points of StarVLA, and every RoboTwin episode matches its exact outcome and terminal step.
