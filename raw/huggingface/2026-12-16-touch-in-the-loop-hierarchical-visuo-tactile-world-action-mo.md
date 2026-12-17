---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.13532
url: https://huggingface.co/papers/2612.13532
arxiv_url: https://arxiv.org/abs/2612.13532
date: 2026-12-16
---

# Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation

We introduce TouchAtlas, a large-scale vision-tactile-language-action dataset of 32,081 multimodal trajectories across 105 tasks and 26 contact behaviors, capturing diverse within-task strategies, shared contact behaviors under different task constraints, and outcomes spanning success, recovery, partial success, and failure. We further propose TouchCompass, a hierarchical visuo-tactile world action modeling paradigm that closes the tactile feedback loop at both the execution and prediction levels. Specifically, touch is integrated across three timescales. A slow visuo-tactile world action model jointly predicts future visual observations, tactile signals, and actions. A fast module corrects current actions with live touch. An intermediate module aggregates live touch and the resulting corrections into an Interaction State that modulates the ongoing denoising of the next chunk. In real-world experiments, TouchCompass achieves an average task score of 73.75, outperforming the strongest baseline by 23 points, and additional pretraining on TouchAtlas further raises it to 79.75. Experiments show robustness to contact perturbations, as well as generalization to unseen objects and initial positions. Project Page (Data, Code & Models): https://bl9cksheep.github.io/touch-in-the-loop/
