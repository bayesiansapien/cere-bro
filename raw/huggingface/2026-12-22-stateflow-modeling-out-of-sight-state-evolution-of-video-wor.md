---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.31529
url: https://huggingface.co/papers/2612.31529
arxiv_url: https://arxiv.org/abs/2612.31529
date: 2026-12-22
---

# StateFlow: Modeling Out-of-Sight State Evolution of Video World Model

Current world models can predict future videos conditioned on control signals and historical observations, but mostly focus on static scenes and fail to model how the world evolves out of sight. We study Out-of-Sight State Evolution, predicting how previously observed states have progressed when they return to view, requiring plausible state evolution and consistent static attributes. To address this, we propose StateFlow. First, Space-Time Aware Memory organizes historical frames in a spatio-temporal space indexed by camera pose and time. When generating each chunk, we select frames to maximize spatio-temporal coverage, providing spatial context and temporal evidence for consistent, plausible state prediction. Second, we introduce a two-stage training curriculum: video-splicing pretraining inserts unrelated clips into videos to simulate camera look-away during event progression, improving generalization across diverse types of state evolution; fine-tuning on a customized dataset then enables smooth world changes along camera-revisit trajectories. Experiments on our benchmark and public benchmarks show that our method outperforms existing baselines.
