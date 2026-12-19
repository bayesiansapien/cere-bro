---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.17766
url: https://huggingface.co/papers/2612.17766
arxiv_url: https://arxiv.org/abs/2612.17766
date: 2026-12-18
---

# Rethinking Exploration in Online RL with Diffusion-Based Robot Policies

Reinforcement learning (RL) offers a promising approach to post-training diffusion-based generalist robot policies through interaction. However, exploration spans a high-dimensional space across denoising steps, action chunks, and task episodes, making useful behavioral variations difficult to discover. Guided by an inference-time study of pretrained policies, we propose PACE-GRPO (Persistent Action perturbations for Concentrated Exploration), a GRPO-based framework that structures exploration along three dimensions. Output-space perturbation injects noise into the final action output while keeping denoising deterministic. Temporally coherent perturbation applies one action offset to all the actions of a chunk and carries it over to the following chunks. Windowed exploration confines perturbations to a short interval within each episode. We evaluate PACE-GRPO with both a world action model and a vision-language-action model. It outperforms state-of-the-art methods across three simulation benchmarks (RoboCasa, LIBERO-Plus, and DexSuite) and on a real robot, with evaluations spanning grippers and dexterous hands. Ablations show contributions from each exploration component. Compared with prior RL methods, PACE-GRPO achieves larger gains over imitation learning baselines.
