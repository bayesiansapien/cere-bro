---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.13194
url: https://huggingface.co/papers/2612.13194
arxiv_url: https://arxiv.org/abs/2612.13194
date: 2026-12-11
---

# TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation

As photorealistic 3D Gaussian avatars become easy to obtain, there is a growing demand to present them in diverse artistic styles for games, film and telepresence. Most existing 3D style transfer methods match the low-level features of a single style image, often through time-consuming per-scene optimization, and therefore retexture the input rather than redraw it in the style. We present TokenBrush, a feed-forward model that redraws a 3D Gaussian avatar in a chosen artistic style in a single pass. To restyle an avatar without losing its identity, it uses token modulation: a pretrained 3D Gaussian tokenizer compresses the avatar into discrete content tokens that capture the person's geometry and appearance, and a learned style token modulates every decoder level to decode them into stylized Gaussians. With this design, a single model handles all its learned styles and supports strength control, style mixing and even per-region stylization, all without retraining. To supervise such redrawing, we build a generative data engine that uses image and video editing models to turn real avatars into over two thousand paired, largely view-consistent stylized samples. Compared with recent optimization-based and feed-forward methods, TokenBrush delivers substantially higher style fidelity and better identity preservation overall on unseen people in four artistic styles such as anime and oil painting, both in experiments and in a user study, and is far faster than the optimization-based ones, at under a second per style. Project page: https://visionary-laboratory.github.io/TokenBrush
