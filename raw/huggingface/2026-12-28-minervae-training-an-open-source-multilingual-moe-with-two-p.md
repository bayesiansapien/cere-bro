---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.27322
url: https://huggingface.co/papers/2612.27322
arxiv_url: https://arxiv.org/abs/2612.27322
date: 2026-12-28
---

# MinervaE: Training an Open-Source Multilingual MoE with Two Pivot Languages

Large Language Models (LLMs) are increasingly capable, yet the data and training processes underlying their capabilities often remain opaque. While recent open-source efforts improve reproducibility, they remain largely English-centric, limiting the study of training strategies that treat multiple languages as equally central. To address this, we introduce MinervaE, an open-source multilingual Mixture-of-Experts (MoE) language model with 20B total parameters, of which 3B are active per token. MinervaE is pretrained on approximately 8.3T tokens spanning 24 European languages, with English and Italian serving as pivot languages. We release the training data, intermediate checkpoints, and comprehensive documentation. MinervaE features a bi-pivot tokenizer optimized for Italian morphology and tokenization efficiency, and a three-stage pretraining strategy that progressively improves data quality. The model achieves strong general performance and leading results on Italian linguistic and cultural benchmarks. MinervaE offers an open, reproducible case study of large-scale multilingual training with dual pivot languages.
