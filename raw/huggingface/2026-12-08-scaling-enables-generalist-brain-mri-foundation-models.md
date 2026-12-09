---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.07385
url: https://huggingface.co/papers/2612.07385
arxiv_url: https://arxiv.org/abs/2612.07385
date: 2026-12-08
---

# Scaling Enables Generalist Brain MRI Foundation Models

Foundation models have emerged as generalists in vision and language, yet brain MRI foundation models typically excel at either classification or segmentation, but not both. Here we show that scale overcomes this trade-off. We introduce BIG-FOMO, a family of 3D vision transformers with up to 1B parameters, pretrained on 2.8M scans from 981 public sources at native resolution. Across 30 tasks, BIG-FOMO outperforms 15 existing methods in overall rank and achieves state-of-the-art performance on both classification and segmentation. Controlled experiments show that transformers benefit substantially more from increased model size and pretraining duration than convolutional encoders, particularly for segmentation. Even with a frozen encoder, BIG-FOMO achieves state-of-the-art classification and retains 94-98% of fine-tuned segmentation performance at a fraction of the compute. Its advantage over existing methods is largest when limited supervision and domain shift coincide, conditions typical of clinical deployment. All pretrained models are publicly available on Hugging Face.
