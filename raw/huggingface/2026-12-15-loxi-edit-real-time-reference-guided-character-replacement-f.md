---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.12697
url: https://huggingface.co/papers/2612.12697
arxiv_url: https://arxiv.org/abs/2612.12697
date: 2026-12-15
---

# Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams

We present Loxi-Edit, a 1.3B four-step autoregressive diffusion model that replaces a performer in live video with the character in a single reference image while preserving the motion and scene. A key challenge is to faithfully follow the motion of each incoming frame while maintaining consistent character appearance across time, achieving real-time throughput under strict latency constraints. With Dual-Stream Asymmetric Attention, each frame query reads only the time-aligned latent from the driving stream. It also attends to the reference image, the first target frame as an attention sink, and a short window of target frames. The four denoising steps run in two pipeline stages on separate GPUs. With Stage-Local Forcing, both steps of each stage reuse the cleanest target history already in its local cache. The first step thus reads history one denoising step cleaner than its query without an extra forward pass or a cross-GPU cache transfer. Within Stage-Local Forcing, we introduce Cross-Timestep Fine-Tuning to learn this cross-timestep dependency before distillation, by jointly training on two copies of the same target sequence noised at the two timesteps of each stage. We synthesize paired training videos by animating two characters in the same scene using a shared source performance. On four RTX PRO 6000 GPUs, Loxi-Edit sustains 41 FPS at 480 x 832, with a mean steady-state latency of 397 ms per frame on a 24 fps input stream. It achieves the highest MLLM-Scores on the short- and long-video benchmarks: 4.397 and 4.372, respectively. In a blind study on 30 selected clips, its first-choice share among the three streaming methods is 64.4%
