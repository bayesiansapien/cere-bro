---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18631
url: https://huggingface.co/papers/2612.18631
arxiv_url: https://arxiv.org/abs/2612.18631
date: 2026-12-15
---

# Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps

Linearizing causal softmax attention using random features (RFs) is a promising approach for reducing the computational and memory costs that grow with sequence length in autoregressive models. Since RF approximation replaces the exponential kernel with an inner product of random feature maps without modifying pretrained model parameters, it can in principle enable training-free attention linearization. Nevertheless, existing RF-based linearization methods have struggled to preserve pretrained model performance without additional training. To understand this gap, we theoretically analyze the limitations of approximating the exponential kernel in softmax attention with RFs. We prove that unbiased RF-based linearization suffers from unavoidable kernel-approximation errors that grow exponentially, even under practical input configurations. Furthermore, we empirically validate our theoretical results and investigate how kernel-approximation errors affect downstream task performance in training-free linearization. We find that a small number of unbiased RF-based kernel approximations with large errors can substantially contribute to downstream performance degradation.
