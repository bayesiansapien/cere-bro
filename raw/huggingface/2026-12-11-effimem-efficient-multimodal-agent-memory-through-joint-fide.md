---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.08451
url: https://huggingface.co/papers/2612.08451
arxiv_url: https://arxiv.org/abs/2612.08451
date: 2026-12-11
---

# EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization

Multimodal agents rely on historical visual observations to support long-horizon decisions, yet retaining such evidence incurs growing context, key-value (KV) cache, and execution costs. Effective memory management must preserve decision-relevant information at appropriate fidelity while accounting for the cost of updating cached history. We introduce EffiMem, a framework that integrates compression-conditioned visual adaptation, loss-guided memory allocation, and cache-aware execution. EffiMem supports multiple historical representation levels, jointly optimizes memory fidelity and rewrite boundaries according to predicted decision loss and serving cost, and consolidates memory updates through shared suffix reconstruction. Across AndroTMem-Bench and MMLongBench-Doc, our fixed-batch memory controller matches or improves upon performance using the full history while reducing execution time by 61-87%, with additional savings in resident KV usage and uncached computation. Joint planning further reduces historical memory tokens by 50.2% and uncached computation by 57.1% relative to fixed-batch control, with comparable GUI completion. Our results establish that jointly optimizing memory fidelity and cache-aware execution is an effective approach to reducing the cost of long-horizon multimodal agents while preserving task performance.
