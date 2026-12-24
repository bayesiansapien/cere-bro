---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.23584
url: https://huggingface.co/papers/2612.23584
arxiv_url: https://arxiv.org/abs/2612.23584
date: 2026-12-23
---

# A Gated MLP Is a Mixture of Rank-1 Experts

We show that gated MLPs and mixture-of-experts (MoE) layers, two standard components of modern AI models, are more closely related than commonly recognized. In fact, a gated MLP is a special case of an MoE layer. To be precise, a gated MLP of hidden width m is functionally equivalent to an MoE with m rank-1 experts whose router uses the same gating function as the gated MLP. This equivalence holds for any activation function and with top-k routing. Conversely, an MoE whose experts are gated MLPs can be computed with a single wide gated MLP and a router. In practice, the difference between gated MLPs and MoE layers is therefore a matter of design: how expressive to make each expert and how sparse to make the gating function.
