---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.21921
url: https://huggingface.co/papers/2612.21921
arxiv_url: https://arxiv.org/abs/2612.21921
date: 2026-12-16
---

# Fish Audio Automatic Turn Detection Technical Report

Natural spoken interaction with a voice agent requires knowing when to speak, wait, and yield the floor based on semantics, prosody, and conversational context. To enable this, we introduce Fish Audio Automatic Turn Detection (ATD), an open-weight multilingual streaming turn detector built to drop cleanly into modular voice-agent pipelines. Across multiple languages, ATD triggers revocable speculative reply drafting after semantically complete utterances and waits through brief mid-sentence pauses. During assistant playback, it separates backchannels such as "mm-hmm" from true barge-ins while filtering out third-party voices and background sounds. ATD combines a causal audio encoder with a 4B-parameter hybrid language-model backbone. It streams the user's audio in 320 ms chunks alongside a binary assistant-state token, predicting a turn token per chunk in a single forward pass. On one NVIDIA H200, our internal multi-session serving engine reaches 7.5 ms median per-chunk latency for a single session and 53.3 ms 99th-percentile latency across 640 concurrent real-time sessions under sustained load. We release ATD's model weights on Hugging Face (https://huggingface.co/fishaudio/realtime1-mini-atd). Readers can also explore and build voice agents at https://fish.ai.
