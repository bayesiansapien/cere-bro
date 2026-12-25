---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.38446
url: https://huggingface.co/papers/2612.38446
arxiv_url: https://arxiv.org/abs/2612.38446
date: 2026-12-24
---

# JevBot: Embodied Decision Models as Efficient Robot-Use Agents

Robot-use agents (RUAs) operate a robot in the way that computer-use agents operate a computer: a vision-language model observes the camera images and decides the next move. However, recent RUAs reason for thousands of tokens before every move, so a single round takes seconds even on a datacenter GPU. We present JevBot, an RUA built on a decision model that generates no text: in each round, it answers eight choice questions about the next keyframe of the arm in one forward pass, and a motion planner moves the arm there. To train a model that does not reason, we introduce robot-use reinforcement learning (RURL): after supervised training on keyframes from demonstrations, the model learns from its own rollouts in simulation with a binary task reward. On RLBench-18, JevBot reaches 59.1% success at 0.331 s per round on one A800, and on a real robot it succeeds in 100 of 120 trials without any real-robot data.
