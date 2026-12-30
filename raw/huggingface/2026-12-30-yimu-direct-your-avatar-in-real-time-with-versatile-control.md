---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45409
url: https://huggingface.co/papers/2612.45409
arxiv_url: https://arxiv.org/abs/2612.45409
date: 2026-12-30
---

# YiMu: Direct Your Avatar in Real Time with Versatile Control

Interactive video generation requires models to respond to a sequence of control signals while maintaining temporal coherence. Recent advances in multimodal conditioning and real-time generation have enabled applications ranging from digital human assistants to interactive video editing and film production. We introduce YiMu, a family of models for interactive video generation. The first model in the series, YiMu v1, focuses on real-time audiovisual avatar generation. Given a reference image, a voice reference, and a stream of text instructions, YiMu v1 jointly generates synchronized speech and video. Users can select the avatar's timbre, direct its speech and body movements, specify how it interacts with objects, and edit the scene during generation. We adapt the bidirectional MiniMax-H3 backbone to causal autoregressive generation through two stages of teacher forcing, first on general videos and then on avatar videos with time-aligned annotations for speech, actions, and edits. We use causal ODE distillation for few-step generation and apply windowed distribution matching distillation over long rollouts to reduce error accumulation and narrow the gap between training and inference. Experiments on minute-long interactive scenarios demonstrate competitive visual quality, audiovisual synchronization, and instruction following. With parallel execution and low-precision inference, YiMu v1 streams 768p video at 24 fps with a TTFT of 900 ms. We plan to extend the YiMu family to camera- and action-controlled streaming video generation models.
