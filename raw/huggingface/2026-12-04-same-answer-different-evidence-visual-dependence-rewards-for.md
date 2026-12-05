---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2611.40308
url: https://huggingface.co/papers/2611.40308
arxiv_url: https://arxiv.org/abs/2611.40308
date: 2026-12-04
---

# Same Answer, Different Evidence: Visual Dependence Rewards for Test-Time Reinforcement Learning

Consensus-based test-time reinforcement learning adapts vision-language models on unlabeled test data by rewarding agreement among sampled answers. Yet responses with the same final answer can differ in their reliance on visual evidence: some draw on the image, while others arrive at that answer primarily through language priors. Answer-consensus rewards do not distinguish between them. Our key insight is that visual dependence should be tested on the evidence each response actually uses rather than on the image as a whole: attention indicates where a response's reasoning looks, and occluding only those regions while keeping the rest of the image reveals whether that reasoning needs them. We propose Visual-Dependence Reward (ViDeR), which augments answer consensus with a response-specific measure of sensitivity to visual evidence. Rather than perturbing the entire image, ViDeR uses each response's reasoning-token attention to identify candidate evidence and selectively occludes the corresponding regions. It then scores the same response under the original and occluded images, measuring the attention-weighted decrease in token likelihood. This score estimates how strongly the response depends on the selected visual evidence and modulates its answer-frequency reward. Consequently, responses with identical final answers can receive different learning signals, without requiring answer labels or region annotations. Across eight benchmarks and six backbones, ViDeR achieves the highest average benchmark score on each backbone among the evaluated methods.
