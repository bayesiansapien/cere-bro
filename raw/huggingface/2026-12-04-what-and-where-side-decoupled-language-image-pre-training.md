---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.02243
url: https://huggingface.co/papers/2612.02243
arxiv_url: https://arxiv.org/abs/2612.02243
date: 2026-12-04
---

# What and Where: Side-Decoupled Language-Image Pre-Training

Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works attempt to enhance the spatial capability of CLIP-style vision encoders. However, by incorporating both semantic and spatial information into the same patch tokens, these methods ultimately end up sacrificing one capability in exchange for the other. Taking inspiration from biological vision, where semantic ("what") and spatial ("where") information are processed by separate cortical pathways, we model the two information as decoupled token sets within a single encoder. We present Side-Decoupled Language-Image Pre-Training (SdLIP), a vision foundation model that decouples visual representation into a full set of patch tokens and a small set of learnable composer tokens. The composer tokens interact with the patch tokens and are aligned to language through captioning supervision on image-text pairs, while the patch tokens are preserved through spatial alignment with the pre-trained SSL backbone. SdLIP surpasses the spatial capability of DINOv3 backbone on depth estimation and semantic segmentation, matches SigLIP2 on general VQA, and achieves the best overall spatial intelligence while substantially improving robotic intelligence. These results suggest that decoupling the "what" and the "where" into complementary token sets inside one encoder is a practical method toward stronger visual representation for physical intelligence.
