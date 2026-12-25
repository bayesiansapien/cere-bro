---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.39464
url: https://huggingface.co/papers/2612.39464
arxiv_url: https://arxiv.org/abs/2612.39464
date: 2026-12-24
---

# SegScale: Exploring Scaling Laws for Generalizable Medical Image Segmentation

Medical image segmentation involves outlining structures across diverse imaging modalities and organs. Existing approaches often rely on task-specific networks or dedicated mask decoders to predict whether each pixel belongs to the target. We found that tracing a boundary one point at a time naturally aligns with the autoregressive generation of large language models. We developed SegScale, a vision-language model that takes an image and a text prompt as input and generates the target's boundary coordinates directly as text. Training and evaluation spanned 270 datasets across 12 imaging modalities. During the training stage, we used 3.62 million images with 16.15 million annotations drawn from 246 datasets after filtering and deduplication. We tested SegScale on 774,619 image-target pairs from 34 public subsets, 77 internal subsets and 24 external datasets. Our results suggest that larger models and more training data improve segmentation performance. We improved mask overlap through reinforcement learning and visualised how the model's attention shifted as it traced each boundary. SegScale demonstrated strong segmentation performance across all three benchmarks. By framing segmentation as next-token prediction, SegScale offers a simple and effective way to make segmentation a native capability of vision-language models, enabling it to benefit directly from advances in training, post-training and inference within the rapidly evolving large language model ecosystem.
