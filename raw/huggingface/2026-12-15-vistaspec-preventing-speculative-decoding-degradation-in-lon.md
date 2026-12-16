---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.14598
url: https://huggingface.co/papers/2612.14598
arxiv_url: https://arxiv.org/abs/2612.14598
date: 2026-12-15
---

# VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents

Recent works accelerate vision-language generation via speculative decoding with lightweight feature-level drafters. However, we find that directly applying existing drafters to long-horizon multimodal agents suffers from steady speedup erosion as interaction turns accumulate. We further analyze the causes of this degradation through controlled experiments, tracing it to unpruned drafter caches with rotary position gaps and past-image shifts in target hidden features. Based on these findings, we introduce VistaSpec, a lossless, retraining-free framework that manages agent history along two dimensions: drafter context and feature alignment. For drafter context, we propose Turn-Aware Context Compaction, which physically prunes distant turns from the draft cache into contiguous gap-free positions to bound latency and restore local attention. For feature alignment, we propose Visually Gated Feature Rectification, which gates a low-rank multi-depth residual on hidden-history target attention mass to realign shifted target features without environment labels. Experiments across three target architectures, seven drafters, and four long-horizon benchmarks show that VistaSpec eliminates trajectory erosion with exact greedy outputs, achieving up to 5.79x decode speedup over autoregressive decoding and 2.29x --2.86x over native drafters. Code is available at https://github.com/Senmo996/VistaSpec-official-code.
