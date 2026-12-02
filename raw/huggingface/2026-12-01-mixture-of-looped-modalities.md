---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.657609+00:00
arxiv_id: 2611.41582
url: https://huggingface.co/papers/2611.41582
arxiv_url: https://arxiv.org/abs/2611.41582
date: 2026-12-01
---

# Mixture of Looped Modalities

Multimodal transformers usually pass every token through the same blocks the same number of times. Mixture-of-Transformers relaxes this by giving each modality its own weights, yet all modalities still share one depth. Looped transformers make that depth adjustable at inference by reusing their blocks, but a looped multimodal core still advances every modality together. Combining the two, we introduce Mixture of Looped Modalities (MoLo), a generative transformer that unties depth across modalities by reusing each modality's core weights on its own depth grid, while joint attention lets an advancing modality read the others' latest state. Because training samples the grids independently and supervises every pass of the generated modality toward its own target, one checkpoint runs any number of loops per modality without retraining. We train one model with 188M trainable parameters for text-to-image and image-to-text generation with continuous flows and ask where depth helps. In both directions, the generated modality improves with more loops, whereas the conditioning modality needs at most one. On five prompt-following benchmarks, MoLo, which also performs image-to-text generation, has a higher average than 13 of 15 published text-to-image generators, including all four above 6B parameters, while using under 3% of their parameters.
