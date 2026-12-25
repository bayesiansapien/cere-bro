---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.35372
url: https://huggingface.co/papers/2612.35372
arxiv_url: https://arxiv.org/abs/2612.35372
date: 2026-12-24
---

# OmniSpeak: Holistic Speaker Grounding of Who, Where, and When in the Wild

Active speaker detection (ASD) determines speaking activity from pre-extracted face tracks, while active speaker localization (ASL) additionally locates speakers through a cascaded detection, tracking, and classification pipeline. We present OmniSpeak, a unified framework that jointly localizes visible speakers and predicts their speaking activity directly from full-frame video. Building on the observation that audio-visual synchronization provides spatial cues for speaker localization, we pretrain dense synchronization across image regions. A query-based decoder then enables end-to-end speaker localization and speaking activity prediction. We further introduce MovieTalk, a 21.9-hour feature-film benchmark with frame-level annotations of on-screen speakers and off-screen speech. OmniSpeak outperforms multi-stage pipelines on all six localization benchmarks. A single model trained across datasets also matches or outperforms dataset-specific specialists on six of seven ASD benchmarks. Finally, a simple diarization pipeline built on OmniSpeak achieves the lowest or tied-lowest error on four of five audio-visual diarization benchmarks.
