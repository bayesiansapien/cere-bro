---
title: "Millie 2: a 177B model at 1M-token context on a 12 GB phone"
date: 2026-12-04
source: HuggingFace Daily Papers (2611.41874)
tags: [on-device, moe, offloading, kv-cache, sparse-attention, quantization]
---

# Millie 2: a 177B model at 1M-token context on a 12 GB phone

**TL;DR.** Millie 2 runs a 177-billion-parameter MoE with a million-token context on a phone with 12 GB of RAM, even though its compressed weights plus attention data take 69.5 GB at that length. On an iPhone 18 Pro it generates 14.1 tokens/s at short context and 9.9 tokens/s answering a question over a million-token document. Two streaming tricks do the work. For weights, it predicts which experts a layer will use and favours experts already resident in RAM. For attention, Residency-Biased Attention (RBA) uses an earlier layer's state to score a compact index of the full history, adds a bonus to KV blocks already in RAM, prefetches missing blocks while earlier layers compute, then runs exact attention on the selected blocks. Quality is recovered by freezing the compressed weights and training only their shared scales under the same expert-selection constraints the phone uses.

<div class="dg-title">The model asks "what is already in RAM?" before it asks "what is best?"</div>
<div class="dg-sub">Both experts and KV blocks get a residency bonus; storage fills the gaps in the background.</div>

```mermaid
flowchart LR
  E["Early layer state<br/><small>cheap lookahead</small>"] --> X["Expert pick<br/><small>bonus if resident</small>"]
  E --> I["History index<br/><small>scores KV blocks</small>"]
  I --> B["Block pick<br/><small>bonus if resident</small>"]
  X --> S["Flash storage<br/><small>prefetch misses</small>"]
  B --> S
  S --> A["Layer compute<br/><small>exact attention, MoE</small>"]
  A --> O["Token<br/><small>9.9 tok/s at 1M</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class E,I input
  class X,B loop
  class S err
  class A core
  class O exit
```

<div class="dg-legend">Blue is lookahead state, amber is the residency-biased choice, red is the slow storage path, purple is compute, green is output.</div>

## Key points
- **Residency bias is a quality-for-bandwidth trade made explicit.** The router and the attention selector are both nudged toward data already in RAM.
- **Prefetch overlaps compute.** The early-layer lookahead buys time to fetch the next layer's misses.
- **Scale-only fine-tuning.** Weights stay compressed and frozen; only shared quantization scales are trained, under the phone's own selection rules, so training sees the same constraint as inference.
- **Results:** 14.1 tok/s short, 9.9 tok/s at 1M tokens on iPhone 18 Pro; close to parent model on reasoning, coding, instruction-following and agent benchmarks; browser and Android agents demonstrated with on-phone inference.

## Gaps
- Phone thermal throttling and battery over sustained 1M-token sessions are not the headline numbers.
- Residency bias changes routing. How much "close to parent" hides on hard reasoning tails is unclear without per-task deltas.

## Relation to prior wiki
- **Pairs with** [KEEP](2026-12-04-keep-dynamic-expert-sparsification.md) the same day: both treat MoE routing as a memory-placement signal. KEEP selects per request at prefill; Millie 2 biases per layer during decode.
- **Extends** the sparse-attention-at-scale thread: SubQ Savant (12-03, 4M tokens priced at $0.10/M) and the Qwen4 sparse-attention budget of 2,048 tokens per query both select a small slice of history. Millie 2 adds "and prefer the slice you already hold."
- Concept pages: [kv-cache](kv-cache.md), [model-pruning-sparsity](model-pruning-sparsity.md), [memory-hierarchy](../hardware/memory-hierarchy.md).

**Source:** [arXiv 2611.41874](https://arxiv.org/abs/2611.41874) · raw: `raw/huggingface/2026-12-03-millie-2-streaming-a-177-billion-parameter-language-model-on.md`
