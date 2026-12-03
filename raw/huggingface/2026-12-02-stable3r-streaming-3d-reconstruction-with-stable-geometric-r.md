---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.41722
url: https://huggingface.co/papers/2611.41722
arxiv_url: https://arxiv.org/abs/2611.41722
date: 2026-12-02
---

# Stable3R: Streaming 3D Reconstruction with Stable Geometric References

Streaming 3D reconstruction has become a critical component for real-time applications. While recent advances have adapted large-scale offline feedforward models into streaming architectures via causal attention and KV-caching, we found they suffer from fundamental instability: the irreversible bias in early frames. This limitation stems from two coupled factors: (1) the existing KV-cache-based causal architecture strictly prohibits access to future information, resulting in information-poor early caches; and (2) current methods typically anchor the pose constraints to the initial frame, amplifying the early bias throughout the sequence. To address these challenges, we propose Stable3R, a holistic framework that establishes stable geometric references by refining historical caches and anchoring poses to prefixes rather than a single initial frame. Specifically, we first introduce a lookahead-augmented attention mechanism, integrating future observations into past caches. Second, we build on a frame-equivariant architecture and adapt relative-pose supervision to causal prefixes, alleviating the reliance on the biased initial frame. Extensive experiments across multiple benchmarks show that our method consistently boosts reconstruction quality within a strictly causal inference schedule.
