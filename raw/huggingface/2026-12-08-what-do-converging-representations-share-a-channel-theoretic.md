---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.08354
url: https://huggingface.co/papers/2612.08354
arxiv_url: https://arxiv.org/abs/2612.08354
date: 2026-12-08
---

# What Do Converging Representations Share? A Channel-Theoretic Content Decomposition of Cross-Modal Alignment

The Platonic Representation Hypothesis holds that the representations of models trained on different modalities converge, as scale grows, toward a shared model of reality. The debate has focused on how similar two representations are, leaving open which content the similarity comes from. This study formalizes that question with the channel theory of Barwise and Seligman. Models are defined as components connected by infomorphisms to a common core that represents the world. In this framework, the content that two models can share is shown to be bounded by the content visible in both observations, and decoding a content from both models is shown to be insufficient for it to contribute to alignment. To decompose alignment into content types, a method based on input-level removal and exact Shapley values over 64 subsets is proposed; on controlled data, every intervention is verified by an impossibility certificate. Preregistered experiments between separately trained DINOv2 vision and Qwen2.5 language models on CLEVR-like scenes and on COCO yield the following findings. The observed alignment does not arise from a shared shortcut. Alignment is carried by a narrow slice of content: object size in controlled scenes, and object nouns, which account for 71% of the gain over the caption skeleton, in natural data. Although color is decoded with high accuracy in both modalities, it does not contribute to the alignment of separately trained models. In natural data, the small contribution of color words is independent of the color in the image and persists unchanged on grayscale images. Caption length also affects alignment independently of content, and in the intermediate layers of the language model the variance concentrates in a few dimensions that track length. The results indicate that measured convergence lies in the content that is visible in both observations and varies most in the data.
