---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.09708
url: https://huggingface.co/papers/2612.09708
arxiv_url: https://arxiv.org/abs/2612.09708
date: 2026-12-09
---

# ZGCM-1.5-27B: A Fully Open Study of the Gains and Limits of Benchmaxxing in Post-Training

We study a form of benchmaxxing: using public benchmarks to diagnose capability gaps and guide post-training on newly constructed tasks screened for contamination. We introduce ZGCM-1.5-27B, a fully open model built from Qwen3.8-27B. Through Environment-Task RSI, we iteratively convert model failures into new executable tasks and environments and collect verified successful trajectories. The training tasks span software engineering, terminal operation, and scientific and professional workflows. On in-distribution evaluations, ZGCM-1.5-27B outperforms both Ornith-1.5-122B and Nex-N2.5-397B and exceeds publicly reported GLM-5.2 scores on most benchmarks. It is competitive with GLM-5.2 on held-out out-of-distribution benchmarks such as ALE and OfficeQA-Pro V2. AI4AI infrastructure optimization and quantization-aware post-training further deliver 3.23x faster training and 3.16x faster MXFP4 inference. Seven findings highlight three lessons about the gains and limits of benchmaxxing. First, rollout-time skills improve both teacher distillation and self-distillation without being required at inference. Second, training on complementary tasks can improve performance on targeted benchmarks and transfer to tasks that require similar capabilities. Third, higher benchmark scores can come at the expense of user experience with longer reasoning, redundant tool calls, and failures to deliver before the context window runs out. We release the model weights, training data, environments, and infrastructure code to support further research on post-training.
