---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18943
url: https://huggingface.co/papers/2612.18943
arxiv_url: https://arxiv.org/abs/2612.18943
date: 2026-12-15
---

# Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model

Existing open image generation models excel in specific verticals such as text rendering, portraits, and aesthetics. Although proprietary models demonstrate preliminary general-purpose generation capability, their pipelines are opaque, often agentic, and computationally heavy. This leaves the open-source community in need of a general, fast, and strong foundation model. To this end, we present Qwen-Image-2.1, a foundation model that unifies text-to-image generation, single- and multi-image editing, and transparent image generation in a single framework. To support general image generation, we use latent-aligned RGB and RGBA VAEs, allowing a model trained in the RGB latent space to adopt the RGBA decoder without retraining. Building on this alignment, we propose Decoupled RGB--RGBA Post-Training: raster-centric reinforcement learning and transparency-aware continual training proceed separately, and on-policy distillation unifies their capabilities, preserving RGB quality gains without RGBA-specific rewards. For fast inference, we design a hybrid-granularity causal attention: textual tokens follow a token-level causal mask to preserve semantic coherence, while image tokens use a chunk-level causal mask, which allows the input images and editing instructions to be pre-computed once as a static KV cache and reused across all denoising steps, thereby reducing inference latency. For 1024x1024 generation with eight same-resolution reference images, this yields a 6.70x end-to-end speedup over the full-attention baseline. The resulting model delivers strong performance, ranking first among open-source models on both text-to-image and single-image editing in LMArena.
