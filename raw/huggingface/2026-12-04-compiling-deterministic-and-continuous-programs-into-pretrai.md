---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.04520
url: https://huggingface.co/papers/2612.04520
arxiv_url: https://arxiv.org/abs/2612.04520
date: 2026-12-04
---

# Compiling Deterministic and Continuous Programs into Pretrained Transformer Weights

Sparse Mixture-of-Experts (MoE) language models leave hundreds of routed experts inactive on calibration prose, creating dormant parameter banks inside pretrained weights. Here we introduce Dominant-Beacon Orthogonal Preemption, a closed-form, zero-gradient compilation method that embeds stateful deterministic and continuous programs exclusively inside calibration-cold experts while keeping every tensor shape, the parameter count, every attention layer, every shared expert, and both vocabulary matrices bit-identical. Triggered by an orthogonal router beacon, these cold-expert circuits execute multi-tenant arithmetic, continuous quantum simulation, in-weight backpropagation, cellular automata, three-dimensional ray casting, and a stateful three-map game engine across distinct MoE architectures. Across three representative compiled builds screened on five capability benchmarks and held-out web text , observed capability changes are small and every paired confidence interval spans zero---in sharp contrast to our dense-host construction, where subspace eviction degrades reasoning accuracy---while cold-expert circuits retain accuracy through moderate benign fine-tuning before decaying over longer horizons due to coupled cold-expert and attention drift. Crucially, calibration-coldness itself is a trivial signature: blindly pruning the least-routed experts removes cold-expert payloads with no detector, and layer-normalized spectral forensics separate tested cold-expert camouflage payloads from clean official checkpoints across model families. Moving a shallow guardrail circuit out of cold experts into active, shared-expert-entangled experts evades both blind pruning and fixed-threshold spectral scanning while persisting under benign fine-tuning and incurring substantial removal cost under tested oracle-guided excision procedures, losing resistance only under trigger-bearing fine-tuning.
