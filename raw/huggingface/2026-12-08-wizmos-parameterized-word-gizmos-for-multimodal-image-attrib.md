---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2611.35512
url: https://huggingface.co/papers/2611.35512
arxiv_url: https://arxiv.org/abs/2611.35512
date: 2026-12-08
---

# Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control

Input prompts to text-to-image models leave many visual choices unspecified, with few ways to explore them. We introduce wizmos (word gizmos): reusable, parameterized controls attached to prompt words, mapping meaningful attribute parameters to corresponding visual changes. Each wizmo exposes a continuous attribute-specific domain, such as a colour wheel or a two-dimensional spatial region, through which users can explore different values of the attribute. Once constructed, wizmos transfer across generations and compose on and across objects, forming a reusable toolbox for exploring the generator's unspecified choices. Our general framework learns mappings from attribute parameters to contextualized text-state offsets in a frozen multimodal diffusion transformer. We fit these mappings to produce continuous visual changes along attribute scales defined through geometric measurements, reference comparisons, or scores from predictors and VLMs. We demonstrate wizmos spanning geometry, appearance, and semantic and perceptual attributes, including specifications and parameterizations unsupported by prior art. We evaluate their accuracy, progression, preservation, transfer and composition, and show applications in interactive editing and exploration. Project page: https://www.cs.toronto.edu/~zhaoqi/wizmos/
