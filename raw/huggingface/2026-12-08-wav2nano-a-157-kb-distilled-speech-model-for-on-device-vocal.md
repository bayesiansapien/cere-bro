---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.00324
url: https://huggingface.co/papers/2612.00324
arxiv_url: https://arxiv.org/abs/2612.00324
date: 2026-12-08
---

# Wav2Nano: A 157 KB Distilled Speech Model for On-Device Vocal Affect Estimation

I distilled Wav2Nano, a 157 KB speech model with roughly 10,000 times fewer parameters than its WavLM teacher, to estimate vocal affect on iPhone and Android. The model scores how energized, assertive, and positive or negative a voice sounds. For ten seconds of speech, Wav2Nano requires 0.840 billion floating-point operations (GFLOPs), compared with 360.624 GFLOPs for WavLM and 1.564 GFLOPs for a Wav2Small reimplementation. On one Apple M3 CPU thread, Wav2Nano scored the same window in 19.52 ms at the median, compared with 35.15 ms for Wav2Small. My first student gave nearly identical arousal and dominance scores and struggled to distinguish happy from angry speech. I kept the architecture fixed and revised the training targets and loss weights. On a 14-speaker CREMA-D subset, the student's AUC for ranking happy speech above angry speech rose from 0.40 to 0.707. This improvement came at the same inference cost.
