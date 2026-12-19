# CommunityKV: graph-partitioned sparse decoding

**TL;DR.** Training-free sparse attention: group tokens that attend to each other (Leiden communities) and read only relevant groups.

<div class="dg-title">Read related groups, not the whole cache</div>
<div class="dg-sub">Graph from attention, no retraining.</div>

```mermaid
flowchart LR
  C["Context"] --> G["Token graph<br/><small>attention edges</small>"]
  G --> L["Communities<br/><small>Leiden</small>"]
  L --> P["Select<br/><small>per step</small>"]
  P --> T["Token<br/><small>faster</small>"]
  class C input
  class G,L core
  class P loop
  class T exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- LongBench v2, Qwen3-8B, 4,096 budget: 31.1% vs 31.4% full, 24.7% Quest, 3.4% GraphKV.
- 131K context, 32K generation: 1.55x to 1.71x faster; 64 ms to 34 ms per token; up to 71% throughput.
- Unreported in the post: graph-build cost on changing agent context.

## Relation to prior wiki

Sits next to Async Attention (12-16, reads cache one step late) and Delta-Softmax (12-17, erases stale entries) on the [KV cache](kv-cache.md) page.

## Source

[Amazon Science](https://www.amazon.science/blog/finding-communities-in-a-token-graph-speeds-up-long-context-llm-inference) (NeurIPS 2026). Raw: `raw/labs/2026-12-19-103514-labs.md`.
