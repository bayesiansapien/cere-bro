---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.32684
url: https://huggingface.co/papers/2612.32684
arxiv_url: https://arxiv.org/abs/2612.32684
date: 2026-12-22
---

# Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators

Video diffusion models generate in the latent space from a separately trained autoencoder. Therefore, their outputs can never be sharper than what autoencoder reconstructs. Although generating raw pixels removes this ceiling, pixel-space models learn semantics slowly and training pixel video from scratch is extremely expensive. We instead turn a pretrained latent video model into a pixel-space model, keeping its semantic and temporal knowledge while dropping the autoencoder. Our Pixel Perceiver replaces the autoencoder and patch embedding of any latent video diffusion transformer, compressing video patches across time into one order-invariant content token for persistent appearance and a few time-anchored motion tokens for temporal changes at each spatial position. It preserves the backbone's native token layout with a token count independent of video length. Fine-tuned from MiniMax-H3, our model achieves a competitive VBench score of 84.78, outperforming the encoder-free PixelUMM while matching the visual quality of its latent counterpart and improving prompt alignment. Project page: https://quandao10.github.io/pixel-perceiver/{quandao10.github.io/pixel-perceiver}
