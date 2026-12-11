---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14317
url: https://huggingface.co/papers/2612.14317
arxiv_url: https://arxiv.org/abs/2612.14317
date: 2026-12-10
---

# Easy to Reconstruct, Hard to Generate: Measuring the Writability of Speech Generation Targets

Speech generators are usually built on representations chosen for how faithfully they reconstruct audio: acoustic codec tokens or semantic speech tokens. We argue for a second criterion: how close a generator trained under a fixed budget gets to the representation's own reconstruction reference, which we call writability. We train the same 350M autoregressive talker, with the same data, architecture, steps and audio exposure, to write ten targets. With reconstruction references within 0.4 CER points, the writability gap on long Chinese and English replies is +0.4-0.8 points for the audio encoder space of a speech LLM (before or after its projector), +1.9 for semantic S3 tokens at a matching frame rate, and +2.9 for codec tokens, across two training seeds. Discreteness accounts for a large part of the codec's gap: regressing the continuous latent of the same codec, rendered by the same decoder, lowers it to +0.9-1.2, though independent recognisers still place it behind the encoder spaces. Continuity is not sufficient either: off-the-shelf Whisper features are as hard as semantic tokens (+2.2), whereas two encoders initialised from the same Whisper model and then trained inside audio LLMs, Qwen2-Audio and Kimi-Audio, are as easy to write as ours (+0.4 and +0.8). Fine-tuning Whisper on in-domain transcription roughly halves its gap whether it is read by its own decoder (+1.0) or by an LLM (+0.7); the difference between readers is within run-to-run variation. On short read sentences only the token targets stay clearly behind, and in a listening test the codec path is rated least natural. We then describe a full-duplex system that speaks in a speech LLM's own audio-input embedding: a 350M talker writes it (2.6% CER), a streaming decoder renders it with a prompted voice, the same frozen LLM reads its own output without re-encoding audio, and first audio arrives in 0.24 s on one H100.
