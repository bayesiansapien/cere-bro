---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14961
url: https://huggingface.co/papers/2612.14961
arxiv_url: https://arxiv.org/abs/2612.14961
date: 2026-12-10
---

# AnomCraft: A Data Pipeline and Benchmark for Mask-Free Reference-Guided Anomaly Generation

Industrial anomaly generation aims to alleviate the scarcity of defective training samples in visual inspection. However, existing methods often rely on defect-specific learning, textual conditioning, or predefined target masks, limiting their ability to accommodate new types of defects and support rich spatial variations. In this paper, we introduce AnomCraft, a unified data pipeline and benchmark for mask-free reference-guided anomaly generation. Given a normal image, an anomaly reference, and a coarse localization instruction, this paradigm enables faithful anomaly transfer and flexible spatial control without predefined target masks. Rather than designing a specialized generative architecture, AnomCraft constructs reference-conditioned training data that empower pretrained image editing models with generalization capabilities in transferable anomaly generation. We further establish a comprehensive benchmark for AnomCraft evaluations in spatial alignment, reference consistency, background preservation, and downstream utility. Experiments across multiple pretrained backbones and model scales demonstrate consistent improvements in generation quality and downstream performance. AnomCraft offers a model-agnostic foundation for studying anomaly generation beyond predefined masks, shifting the emphasis from explicit spatial specification to data-driven learning of transferable reference-guided synthesis capabilities. Code and data are available at: https://github.com/mdswyz/AnomCraft
