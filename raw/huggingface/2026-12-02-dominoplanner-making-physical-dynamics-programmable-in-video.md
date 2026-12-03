---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.02403
url: https://huggingface.co/papers/2612.02403
arxiv_url: https://arxiv.org/abs/2612.02403
date: 2026-12-02
---

# DominoPlanner: Making Physical Dynamics Programmable in Video Generation

Physically grounded video generation aims to synthesize visually realistic videos that faithfully obey physical laws. While existing approaches offer effective control over appearance and coarse motion, they struggle to model complex physical interactions and their underlying causal dependencies. To address this deficiency, we propose DominoPlanner, a framework that learns to compose code tools into physically grounded, executable plans, explicitly computing interactions and coordinating dependent events prior to video synthesis. To turn these symbolic plans into reliable generator inputs, we introduce PhyHarness to execute each plan and verify it against event specifications. It then routes the resulting numerical, structural, and appearance controls into frozen video generators across diverse conditioning modes. Training a planner to produce the verifiable plans requires supervision over tool execution. Therefore, we curate DominoPlanner-100K, a dataset of verified code tool trajectories and routing decisions. With it, we employ supervised finetuning to bootstrap tool composition and reinforcement learning to further refine decisions via solver feedback and selective video rollouts. Extensive experiments on PhyGenBench, VideoPhy-2, and the VBench-2.0 physics suite demonstrate consistent improvements across diverse general video generation backbones. To further evaluate cascading causal interactions beyond single events, we propose DominoChainBench, a benchmark of multistage event chains on which our method achieves substantial gains in causal consistency. In essence, physical reasoning becomes a policy over executable controls, shifting causal dynamics from implicit pixel prediction to verifiable code execution.
