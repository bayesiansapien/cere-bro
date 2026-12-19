---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.27478
url: https://huggingface.co/papers/2612.27478
arxiv_url: https://arxiv.org/abs/2612.27478
date: 2026-12-18
---

# PixelPrism: Efficient High-Res Pixel Diffusion with High-Fidelity Preview

Pixel diffusion models are strong text-to-image generators with high pixel-level fidelity. However, most of them have not sufficiently addressed efficient high-resolution generation, and this inefficiency is more severe in practice, as a user may try several prompts and seeds but intend to keep only the most desirable image. Existing solutions either use larger image patches, which lose fine detail, or upsample a low-resolution sample in a separate stage, which changes the desired content or adds little detail. We observe that pixel space allows high-resolution generation to be decoupled across resolutions. Accordingly, we present PixelPrism, a unified denoising framework with two branches. Specifically, the coarse branch, a frozen pretrained pixel diffusion model, denoises the semantic structure at low resolution, and its sample is a generation preview. The following lightweight prism branch then adds the fine detail at high resolution, and closed-form timestep matching lets both branches denoise the same image in one sampling loop. With DeCo and PRX-Pixel as the coarse branch, PixelPrism samples 2.1times faster than DeCo at 1K and 7.3times faster than PRX-Pixel at 4K, while its output stays consistent with the preview.
