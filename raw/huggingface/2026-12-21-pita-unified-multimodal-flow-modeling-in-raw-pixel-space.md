---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.30448
url: https://huggingface.co/papers/2612.30448
arxiv_url: https://arxiv.org/abs/2612.30448
date: 2026-12-21
---

# PITA: Unified Multimodal Flow Modeling in Raw Pixel Space

Unified continuous multimodal flows model images and text inside a single flow-matching Transformer, yet existing methods still operate in frozen latent spaces through external visual codecs. This design imposes a single-encoder trade-off between spatial structure and semantics, adds deployment overhead, and relies on lossy fixed-resolution representations. In this work, we propose PITA, a unified continuous multimodal flow operating directly on raw pixels without external visual encoders or decoders at inference. During training, PITA internalizes complementary geometric and semantic priors into a middle Transformer layer through bidirectional dual-teacher alignment, paired with stabilized single-pass pixel-text flow modeling and confidence-gated parallel text decoding. Controlled comparisons show that training-time dual-teacher supervision breaks the single-encoder trade-off of frozen codecs with less than half the deployed parameters, improves steadily with model scale, and also boosts the weaker modality of frozen-codec backbones. Trained from scratch without pretrained language models, PITA matches or surpasses strong generation-only, LLM-initialized, and latent-flow baselines on text-to-image generation at half the sampling evaluations, while leading non-LLM unified models across most visual understanding benchmarks. Combining zero visual-codec overhead with single-pass guided generation and few-step parallel decoding, it runs 1.6times faster on generation and 6.5times faster on visual question answering than JUICE-2B on a single GPU with far fewer deployed parameters. Operating directly in pixel space further enables local image editing with bit-exact preservation outside edited patches, order-free coupled spatial planning, and zero-shot resolution and aspect-ratio extrapolation.
