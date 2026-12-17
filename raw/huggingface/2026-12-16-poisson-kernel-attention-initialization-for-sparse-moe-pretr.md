---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.12933
url: https://huggingface.co/papers/2612.12933
arxiv_url: https://arxiv.org/abs/2612.12933
date: 2026-12-16
---

# Poisson-Kernel Attention Initialization for Sparse MoE Pretraining

Sparse Mixture-of-Experts (MoE) architectures substantially improve language model scaling, but routed experts in shallow layers are observed to stop updating and shrink early in pretraining as expert sparsity grows under AdamW. We address this issue with a simple, hyperparameter-free multi-scale attention initialization based on the Poisson kernel. Given standard rotary attention, our method initializes rotary query-key biases via RoPE's frequency hierarchy into local-to-global lookback windows across heads, and rescales each head's output projection to match the initial variance of uniform attention. On a 5B-parameter MoE activating 8 of 512 routed experts per token, our initialization reaches the 20k-step validation loss of standard, local-convolution, and auxiliary-loss baselines using 39%, 26%, and 18% fewer tokens, respectively. It also activates attention across all layers and keeps shallow experts actively learning without altering the model architecture or training objective. This approach is motivated by our finding that in bias-free rotary attention, purely positional scoring starts at a zero-gradient saddle point that deeper layers escape first. Once deeper layers monopolize local context, earlier attention layers stay idle and pass only single-token inputs to shallow experts, starving them of learnable signal.
