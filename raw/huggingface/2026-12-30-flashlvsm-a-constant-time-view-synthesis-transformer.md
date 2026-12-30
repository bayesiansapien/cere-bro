---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46632
url: https://huggingface.co/papers/2612.46632
arxiv_url: https://arxiv.org/abs/2612.46632
date: 2026-12-30
---

# FlashLVSM: A Constant-Time View-Synthesis Transformer

Latent scene representations have emerged as a promising alternative for novel view synthesis, encoding multi-view observations into learned features without relying on predefined geometric primitives or rendering operations. Despite their promise, realizing them with modern neural architectures, such as transformers, often incurs substantial rendering cost. As the number and resolution of source views increase, every target token repeatedly attends to a growing set of source tokens through a deep neural renderer, causing the rendering cost to grow rapidly. We present FlashLVSM, a constant-time view-synthesis transformer co-designed around four complementary principles. A richer, more 3D-expressive latent representation enables us to use a lightweight decoder without sacrificing rendering quality. We independently encode spatially coherent groups of source views and select the most relevant group for each target, improving both encoding efficiency and rendering quality in many-view settings. Target-aware token pruning further reduces the number of source tokens, while mixed-precision inference accelerates the remaining decoder computation. Together, these designs keep the computational cost of the neural renderer independent of the number of source views after group retrieval. FlashLVSM renders 256times256 images at 188 FPS on a single consumer-grade GPU, maintaining its speed from 32 to 256 input views, and is over 100times faster than LagerNVS at 256 views. Despite these computational savings, FlashLVSM consistently outperforms LagerNVS in rendering quality, achieving up to 7.84 dB higher PSNR.
