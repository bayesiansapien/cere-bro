---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.06439
url: https://huggingface.co/papers/2612.06439
arxiv_url: https://arxiv.org/abs/2612.06439
date: 2026-12-15
---

# Flux Learns to Write

Multimodal Diffusion Transformers (MM-DiTs) jointly attend to image and text tokens, introducing image-to-text feedback and implicit visually grounded semantics, making them promising for unified understanding and generation. However, existing approaches largely expose this capability only through pixel-level grounding and editing, while their reliance on full-sequence text denoising limits coherent long-range reasoning over jointly grounded visual and textual information. Moreover, weak cross-modal coupling limits visual feedback to textual reasoning, leading to semantic misalignment. We propose UniFlux, which adapts a pretrained MM-DiT for multimodal understanding using block-wise discrete flow matching, for long and coherent multimodal reasoning while preserving its generation prior. We further introduce X-GRPO, a cross-modal reinforcement-learning objective that couples separately normalized text- and image-side advantages through positive-gated multiplicative credit, assigning positive rollout credit only when both reasoning quality and image-regeneration fidelity exceed their respective group baselines. Across eleven understanding and generation benchmarks, UniFlux achieves strong performance, with leading results on multiple benchmarks among the evaluated unified models.
