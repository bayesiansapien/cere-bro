---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.05684
url: https://huggingface.co/papers/2612.05684
arxiv_url: https://arxiv.org/abs/2612.05684
date: 2026-12-08
---

# Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection

AI generated video detection aims to distinguish synthetic content from real videos. Dense readout aggregates features from pretrained visual encoders into video level representations. However, processing the full token grid mixes subtle temporal cues with redundant scene content, increasing downstream costs and diluting discriminative evidence. To address these challenges, we introduce Punctum, a framework that integrates with a range of pretrained image and video backbones to select the most informative subset of tokens and adapt contextual features for video detection. To identify these tokens while accounting for spatial displacement, we design a spatiotemporal token selection module that prioritizes locations with large residuals after local feature matching across adjacent time slices. To strengthen the temporal cues at these locations, we develop a context-guided evidence adaptation module that refines selected features and uses global video context to guide their fusion across encoder layers. From these fused features, we learn a video representation using labeled source videos and apply real reference scoring in the resulting feature space, treating local deviations from real training representations as evidence of generation. Experiments show that Punctum requires only 1.4% of tokens for downstream readout to outperform readout using all tokens and uniform sampling with the same token budget, while consistently improving detection across multiple pretrained visual encoders.
