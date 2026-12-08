---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.045321+00:00
arxiv_id: 2612.06721
url: https://huggingface.co/papers/2612.06721
arxiv_url: https://arxiv.org/abs/2612.06721
date: 2026-12-07
---

# Rethinking Text-First Pretraining for Audio Language Models

How should a fixed pretraining budget be allocated when extending a language model from text to audio? Large Audio Language Models (LALMs) are often built by starting from a pretrained text-only language model and then adding audio tokens through continued pretraining. This text-first strategy reuses an already capable linguistic backbone, but it also commits part of the total training budget to a text-only objective before the model begins joint text--audio learning. Determining whether this sequential allocation is more effective than learning both modalities from the beginning requires a controlled comparison. We therefore compare text-first continued pretraining (CPT) with joint text--audio pretraining from scratch (SPT) under matched end-to-end training budgets. We conduct a controlled sweep over training budgets, text--audio mixture ratios, and model scales while holding the decoder-only architecture and data sources fixed across CPT and SPT. Across the evaluated settings, SPT generally achieves a better balance between text and audio performance than CPT. Because cumulative text--audio allocations are matched, the observed gap cannot be explained by the budget consumed by text replay alone. Instead, the results highlight the importance of when the text-only and audio-side objectives are introduced during training. SPT's advantage, however, does not appear to arise from simple positive cross-modal transfer, as the two objectives can still interfere. Together, these findings are consistent with the view that allowing both objectives to shape the model throughout training supports a better balance between text and audio capabilities. This trend extends to a Mixture-of-Experts architecture and a speech-generation objective, and persists after supervised fine-tuning on speech question answering.
