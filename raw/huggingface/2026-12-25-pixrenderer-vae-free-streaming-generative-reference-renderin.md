---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.41443
url: https://huggingface.co/papers/2612.41443
arxiv_url: https://arxiv.org/abs/2612.41443
date: 2026-12-25
---

# PixRenderer: VAE-Free Streaming Generative Reference Rendering

Generative reference renderers turn the rough output of a game engine or simulator into photorealistic video. Interactive use asks for efficiency, since each chunk must appear with little delay, and for controllability, since a reference can be anything from a precise depth map to a few coarse boxes. The 3D VAE in current renderers works against both: it slows down the input, tints the output with the colours of the reference, and takes longer to decode a chunk than few-step denoising takes to generate it. We present PixRenderer, a 5B VAE-free streaming generative renderer that runs entirely without one at inference. For the input, VAE-Free In-Context Structure Conditioning learns geometry from references with randomly changed colours and reuses the encoded structure across denoising steps, while a user-set adherence strength decides how closely each reference is followed, even after distillation to four steps. For the output, a Feature-Coupled Streaming Decoder maps the internal features of the frozen backbone straight to pixels with 2D convolutions and fuses them over time to keep motion smooth. At the same overall quality as an otherwise identical model with the 3D VAE, PixRenderer runs twice as fast on a single GPU, needs nearly half the peak memory, and responds 2.3x sooner. On two workstation GPUs, it reaches real time at 25.65 FPS. It also outperforms streaming renderers of similar size in general rendering, long-horizon rollouts, and geometry-conflict control, showing that speed need not come at the expense of quality or control.
