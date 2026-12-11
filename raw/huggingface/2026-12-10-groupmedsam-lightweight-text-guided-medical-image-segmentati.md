---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14050
url: https://huggingface.co/papers/2612.14050
arxiv_url: https://arxiv.org/abs/2612.14050
date: 2026-12-10
---

# GroupMedSAM: Lightweight Text-Guided Medical Image Segmentation via Group Fusion

Foundation models such as SAM and MedSAM have exhibited strong out-of-distribution generalization for medical image segmentation; however, their reliance on geometric prompts limits their ability to resolve nested anatomical ambiguities (e.g., discriminating the left ventricle from the surrounding myocardium). Recent text-guided models, including BiomedParse and SAM3, alleviate this limitation but require hundreds of millions of parameters and costly training. To address these challenges, we propose GroupMedSAM, a lightweight framework that enables class-specific text-driven segmentation while keeping the LiteMedSAM backbone frozen. It introduces a 4.8M-parameter Group Fusion Layer that aggregates encoder features into structure-aware tokens and integrates them with BiomedCLIP text embeddings. Instead of requiring explicit geometric prompts at inference, GroupMedSAM maps text-conditioned structural representations into the prompt-embedding space of the frozen LiteMedSAM decoder, allowing textual queries to guide segmentation analogously to box prompts. To the best of our knowledge, GroupMedSAM is the first MedSAM-based framework to support class-specific text-driven segmentation through prompt-embedding adaptation without backbone fine-tuning. By injecting semantic guidance into the frozen decoder, it provides a lightweight mechanism for effectively alleviating nested anatomical ambiguity caused by purely geometric prompting. With only 4.8M trainable parameters, GroupMedSAM outperforms MedSAM across five benchmarks (ACDC, MSD Liver, MSD Brain Tumor, G1020, and UK Biobank) and achieves performance comparable to large text-guided segmentation models, while using less than 1.1% of their trainable parameters. The code is released at https://github.com/AnghongDu/GroupMedSAM.
