# Prefix-Cache Thrashing (2612.29390)

**TL;DR.** Agent servers that run above their no-cache throughput depend on prefix-cache hits. A surge can remove the hits for good. Capping live sessions prevents it.

<div class="dg-title">Above the no-cache speed, hits can vanish</div>
<div class="dg-sub">The cap is the only stabiliser.</div>

```mermaid
flowchart LR
  S["Session surge<br/><small>200 agents</small>"] --> G["Session cap<br/><small>bounded admission</small>"]
  G --> H["Hits kept<br/><small>stable queue</small>"]
  S --> E["No cap<br/><small>eviction churn</small>"]
  E --> Q["Queue grows<br/><small>full prefill</small>"]
  class S input
  class G loop
  class H exit
  class E,Q err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- FCFS with LRU: stability threshold equals all-miss capacity regardless of hit cost (proof).
- SGLang and vLLM: 1-minute surge of 200 sessions caused persistent thrashing in 30/30 initial 7B/8B runs; median latency up 20.8x to 35.4x or more, uncached prefill 9.5x to 25.9x.
- Bounded concurrency prevented it (30/30). Load-aware escape routing cascaded a surge to all 4 replicas (13.7x median latency vs per-replica caps).
- Limits: 7B to 32B models, small clusters.

## Relation to prior wiki

Adds a stability view to the [KV cache](kv-cache.md) page, which so far tracked capacity and placement. Matters for [LLM routing](../ai-routing/llm-routing.md): spill-over routing can spread the collapse.

## Source

[arXiv 2612.29390](https://arxiv.org/abs/2612.29390). Raw: `raw/kurate/2026-12-19-cs-lg.md`.
