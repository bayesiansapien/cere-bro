---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16118
url: https://huggingface.co/papers/2612.16118
arxiv_url: https://arxiv.org/abs/2612.16118
date: 2026-12-11
---

# Towards Trustworthy Change Captioning: A Semantic-Guided Framework for Hallucination Suppression in Remote Sensing Images

Remote sensing image change captioning (RSICC) aims to describe bi-temporal changes with natural language, but its reliability is often compromised by object hallucination and insufficient direction-aware modeling. Existing methods may generate visually plausible but non-existent entities due to ambiguous overhead imagery, while symmetric change operators provide limited cues for distinguishing appeared from disappeared objects. To address these issues, we propose TrustCC, a reliability-oriented framework that enhances semantic grounding and asymmetric change perception for trustworthy change captioning. Specifically, TrustCC mines scene-level semantic priors from bi-temporal images via a vision-language foundation model (VLM) and grounds them into visual features to alleviate semantic ambiguity. It further introduces a semantic-guided asymmetric change perception operator that decomposes temporal differences into "addition" and "removal" streams for more explicit transition modeling. A visual-semantic fusion decoder then adaptively integrates cross-modal contexts for caption generation. Crucially, we adapt Caption Hallucination Assessment with Image Relevance (CHAIR) to the RSICC evaluation protocol for reference-based object hallucination assessment, complementing conventional captioning metrics. Extensive experiments on LEVIR-CC and WHU-CDC demonstrate that TrustCC achieves competitive scores of 79.79 and 88.91 on the unified captioning metric S_m^*, while reducing instance-level CHAIR_i to 8.72% and 10.87%, respectively. Code and weights will be available at https://github.com/zxXie-Air/TrustCC after a possible publication.
