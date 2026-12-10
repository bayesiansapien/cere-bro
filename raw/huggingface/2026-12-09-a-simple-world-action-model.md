---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.07966
url: https://huggingface.co/papers/2612.07966
arxiv_url: https://arxiv.org/abs/2612.07966
date: 2026-12-09
---

# A Simple World Action Model

World action models (WAMs) use visual world modeling to guide action prediction from current observations. In the setting of next-action-chunk prediction on tasks seen during training, existing WAMs often use downstream visual fine-tuning, future imagination, and iterative action denoising to turn pretrained vision models into robot policies. But are these mechanisms necessary? We show that good pretrained visual features suffice. We introduce FAR (feature-to-action regression), a simple and fast WAM recipe that regresses actions directly from frozen visual features using only an L_1 loss. It generates action chunks in one forward pass without future imagination and keeps the vision backbones fixed during training. We implement FAR with seven pretrained visual encoders and evaluate it on LIBERO, RoboTwin 2.0, and real-world conveyor grasping tasks. Our best configurations achieve 98.50% success on LIBERO and 93.00% on RoboTwin 2.0, comparable to leading WAMs. On real-world conveyor grasping tasks, FAR achieves 60% success at 6.0 cm/s, compared with 0% for FastWAM and π_{0.5}. Thanks to FAR's algorithmic simplicity and hardware acceleration, our fastest configurations achieve median H100 latencies of 5.70 ms on LIBERO and 5.72 ms on RoboTwin 2.0 (I/O excluded). To our knowledge, in this setting, FAR is one of the simplest and fastest (when hardware accelerated) WAM recipes to date, with highly competitive performance. Project page: https://haodong2000.github.io/FAR/
