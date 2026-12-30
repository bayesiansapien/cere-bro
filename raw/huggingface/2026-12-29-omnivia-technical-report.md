---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45296
url: https://huggingface.co/papers/2612.45296
arxiv_url: https://arxiv.org/abs/2612.45296
date: 2026-12-29
---

# OMNIVIA Technical Report

We present OMNIVIA, the first open-source Russian omni-modal system for real-time full-duplex dialogue. The system is built on a tandem architecture combining an external language model, Thinker, with a 3B-parameter full-duplex speech model, Talker. While Thinker prepares a response, analyzes a video stream, or invokes external tools, Talker continues interacting with the user. Talker can simultaneously listen and speak, sustain the conversation with short backchannels, and react to interruptions with an 80 ms control step. This tandem architecture makes it possible to expand the assistant's intellectual capabilities without retraining the speech model. The system also supports voice cloning from an audio sample. To train Talker, we developed two large-scale data preparation pipelines: one for annotating natural dialogues and another for generating synthetic full-duplex dialogues with modeled backchannels and interruptions. To optimize dialogue dynamics, we developed a reinforcement learning method based on GRPO with frame-level reward assignment, which improves active listening accuracy and reduces interruption reaction time. INT8 quantization and streaming inference optimizations allow running Talker in real time on a single consumer RTX 3080 GPU with 10 GB of VRAM. On a Russian adaptation of Full-Duplex-Bench-v2, the system achieved an average score of 4.48 out of 5 per turn.
