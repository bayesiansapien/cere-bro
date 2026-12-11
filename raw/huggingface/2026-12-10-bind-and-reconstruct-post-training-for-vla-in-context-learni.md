---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14355
url: https://huggingface.co/papers/2612.14355
arxiv_url: https://arxiv.org/abs/2612.14355
date: 2026-12-10
---

# Bind-and-Reconstruct Post-Training for VLA In-Context Learning

Vision-Language-Action (VLA) policies are fine-tuned to perform new tasks. However, fine-tuning for each newly encountered task incurs cumulative computational costs and task execution delays. Recent approaches thus enable In-Context Learning (ICL) in VLA policies through post-training, since pretrained VLA policies do not readily support ICL. Yet these approaches do not fully utilize demonstration information given as context, limiting task adaptation. To address this, we propose BRIDGE (Binding and Reconstruction for In-context Demonstration-Guided Execution), a post-training recipe that enhances the use of multimodal information in demonstrations by (1) binding action tokens to observation and instruction tokens within each demonstration to better capture their mappings and (2) reconstructing demonstration actions to encourage the use of demonstration information when predicting actions for the query. Experiments on multiple VLA backbones and benchmarks show that BRIDGE enables effective adaptation to new tasks, making use of multimodal information and outperforming state-of-the-art VLA ICL methods.
