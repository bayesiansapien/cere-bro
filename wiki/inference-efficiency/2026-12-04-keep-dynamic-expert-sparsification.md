---
title: "KEEP: per-request expert pruning for MoE decoding"
date: 2026-12-04
source: HuggingFace Daily Papers (2611.36547)
tags: [moe, pruning, sparsity, serving, offloading]
---

# KEEP: per-request expert pruning for MoE decoding

**TL;DR.** Static expert pruning (deleting the same routed experts for every user) stalls at about 50% sparsity: past that, MoE models either collapse or become task-specific. KEEP argues the reason is that expert importance is concentrated within one prompt but differs across prompts, domains, and between prefill and decode. So KEEP runs prefill on the full model, feeds the prefill's routing statistics to a small offline-calibrated linear predictor, and keeps only the experts this request will need for decoding. A co-designed serving engine places that kept set across GPU, host memory and disk so decode never touches disk. Across three MoEs from 35B to 749B parameters it keeps at least 99% of dense accuracy at 50% sparsity and 90-97% at 75%, and lifts decode throughput up to 3x over specialized MoE offloading engines such as FreeToken.

<div class="dg-title">Prefill picks the experts; decode only sees the kept set</div>
<div class="dg-sub">The predictor is the only new learned part, and it is a linear map.</div>

```mermaid
flowchart LR
  P["Prompt<br/><small>full request</small>"] --> F["Full prefill<br/><small>all experts live</small>"]
  F --> R["Routing stats<br/><small>which experts fired</small>"]
  R --> L["Linear predictor<br/><small>calibrated offline</small>"]
  L --> K["Kept experts<br/><small>25-50% of total</small>"]
  L --> D["Dropped experts<br/><small>stay on disk</small>"]
  K --> G["Decode<br/><small>GPU plus host only</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class P input
  class F,R core
  class L loop
  class K,G exit
  class D err
  linkStyle 4 stroke:#e03131,stroke-width:2px
  linkStyle 5 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the full model at prefill, amber is the selection, green is what decode keeps, red is what it drops.</div>

## Key points
- **Static vs dynamic objective** is the whole argument: the same 50% cut that kills a static pruner is safe when chosen per request.
- **Prefill is the profiler.** No extra pass: the routing decisions the model already made tell you what decode will need.
- **Placement co-design:** kept experts split across GPU and host RAM; disk is never on the decode path.
- **Results:** at least 99% dense accuracy at 50% sparsity, 90-97% at 75%, three MoEs 35B-749B; up to 3x decode throughput vs FreeToken; enables GPU-only or GPU+host decode where it previously did not fit.

## Gaps
- Long multi-turn agent sessions drift in topic. If later turns need experts that prefill did not predict, the kept set must be refreshed; cost of that refresh is not the headline.
- Batch serving: different requests keep different experts, so the kept-set union grows with batch size. The win is clearest at batch 1 (local, edge).

## Relation to prior wiki
- **Same lever as** [Millie 2](2026-12-04-millie-2-177b-on-phones.md) (same day), which predicts experts per layer and prefers ones already in RAM. Two papers in one window turn MoE routing into a memory-residency signal.
- **Extends** Model Carving (11-24, learned gates that remove whole sublayers during pretraining) and the 11-26 FFN intrinsic-dimension result (prune by measured per-layer demand): KEEP takes "allocate by demand" down to the per-request level.
- Contrasts with the routing-as-compute view in [llm-routing](../ai-routing/llm-routing.md): here the router's output is used as a cache hint, not a quality decision.
- Concept page: [model-pruning-sparsity](model-pruning-sparsity.md).

**Source:** [arXiv 2611.36547](https://arxiv.org/abs/2611.36547) · raw: `raw/huggingface/2026-12-03-keep-dynamic-expert-sparsification-for-mixture-of-experts-mo.md`
