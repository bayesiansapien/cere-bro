---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24482
url: https://huggingface.co/papers/2612.24482
arxiv_url: https://arxiv.org/abs/2612.24482
date: 2026-12-16
---

# Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models

Foundation models are increasingly used as pretrained backbones for dense prediction tasks in Earth observation, such as segmentation, where downstream adaptation is commonly performed by attaching large hierarchical decoders, such as UPerNet, to backbone features. While often effective, this design inherits assumptions from classical segmentation pipelines, namely that the extracted features are already well-suited to the downstream task. In this work, we show that this is not always the case across diverse Earth observation semantic segmentation tasks. We therefore revisit the downstream adaptation stage of foundation models for Earth observation segmentation and investigate whether such heavy decoder architectures are necessary. We propose a lightweight adaptation framework that augments the backbone with a detail-oriented input encoding module and an efficient segmentation head that integrates these features with pretrained foundation model representations. Compared with commonly used decoder-based approaches, the proposed design requires significantly fewer additional parameters while maintaining strong computational efficiency. Extensive experiments across seven optical and multispectral Earth observation segmentation datasets and multiple backbone architectures show that the proposed approach consistently outperforms standard UPerNet-based fine-tuning while requiring substantially less memory and compute. These results suggest that effective adaptation of foundation models for Earth observation should prioritize efficient feature upsampling and detail-oriented input encoding over increasingly complex decoder architectures. Code: https://github.com/wolfilip/FMRefineSeg.
