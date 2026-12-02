---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.659791+00:00
arxiv_id: 2611.38945
url: https://huggingface.co/papers/2611.38945
arxiv_url: https://arxiv.org/abs/2611.38945
date: 2026-12-01
---

# LandV: Multimodal World Modeling for Autonomous Driving via Modality-Aligned Asymmetric Dual-Stream Architecture

Joint video-LiDAR generation is essential for multimodal driving world models to simulate dynamic scenes with consistent visual and geometric observations. However, existing approaches either compromise modality-specific modeling through shared generative backbones or limit cross-modal interaction by relying on intermediate scene representations. We propose LandV, an asymmetric dual-stream multimodal world model for autonomous driving that preserves modality-specific LiDAR and Video generation while enabling effective cross-modal interaction through explicit constraints on geometric correspondences. Specifically, our LandV employs dedicated generative streams tailored to the characteristics of each modality, with a lightweight, VAE-free LiDAR branch and a Local Geometry Refinement (LGR) head for fine-grained geometric modeling. To effectively coordinate the two streams, our LandV presents geometry-guided bidirectional cross-attention for efficient cross-modal interaction and an Adaptive Reciprocal Alignment (ARA) loss to ensure cross-modal consistency. A unified benchmark is established on nuScenes covering generation quality, video object consistency, and cross-modal geometric alignment for extensive evaluation, where the results demonstrate that our LandV achieves very competitive generation quality for both modalities while substantially improving cross-modal geometric consistency.
