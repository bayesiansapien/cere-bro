---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.29867
url: https://huggingface.co/papers/2612.29867
arxiv_url: https://arxiv.org/abs/2612.29867
date: 2026-12-21
---

# Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models

We introduce Drift-WAM, a method for training one-step world-action models (WAMs) without a pretrained multi-step teacher. Recent efficient WAMs compute video features in a single pass, but iterative action sampling still dominates latency, and sampling actions in one step lowers the success rate on RoboTwin 2.0 from 93.1% to 68.9%. We address this drop by tailoring each branch's objective to its role in one-step control. For the video branch, we find that action prediction depends on how much of the future its single-pass features capture rather than on the quality of the generated video, and propose Future Video Alignment (FVA), which aligns these features with those computed from the ground-truth future. For the action branch, a drifting loss applied separately to each action component samples from a multimodal action distribution in one step. Drift-WAM outperforms prior one-step WAMs on RoboTwin 2.0, LIBERO, and LIBERO-Plus and achieves the highest average success rate across four real-robot tasks, reaching 92.6% on RoboTwin 2.0 at 45.5 ms per action chunk, 3.9x faster than its ten-step base model.
