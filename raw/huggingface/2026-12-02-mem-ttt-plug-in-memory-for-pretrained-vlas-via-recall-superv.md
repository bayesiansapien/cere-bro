---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.35793
url: https://huggingface.co/papers/2611.35793
arxiv_url: https://arxiv.org/abs/2611.35793
date: 2026-12-02
---

# Mem-TTT: Plug-in Memory for Pretrained VLAs via Recall-Supervised Test-Time Training

Test-time training (TTT) equips vision-language-action (VLA) policies with episodic memory by adapting fast weights online. However, training one flat state end to end with the action loss can overwrite early cues, leaves retention unsupervised, and forces slow sequential optimization. We present Mem-TTT, a plug-in, self-supervised multimodal memory bank for pretrained VLAs. Parallel visual and action streams write frozen-VLM tokens and executed action chunks into bounded short-window fast-weight encoders, then recursively fold completed windows into a hierarchical merge tree in logarithmic depth. Supervised via timestamped recall to reconstruct past visual features and actions from raw demonstrations, memory learning decouples from policy control, unlocking exact offline causal caching and 7.1times faster policy optimization steps via near-zero-initialized gated adapters. Across VLA backbones, Mem-TTT boosts GR00T N1.7 on RMBench from 23.4% to 79.9%, nearly doubles π_{0.5} success on RoboMME while outperforming the benchmark's end-to-end TTT baseline by 12.7 points, and lifts four-task mean success on real-robot bimanual dexterous manipulation from 33.5% to 77.8%. Project website: https://mem-ttt.github.io/
