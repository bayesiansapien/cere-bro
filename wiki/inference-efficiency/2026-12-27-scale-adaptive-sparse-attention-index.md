# SCALE: adaptive-resolution indexing for sparse attention (2612.09048)

**TL;DR:** Sparse attention reads only the most relevant past tokens, but searching for them is slow at long context. SCALE summarizes varied regions finely and uniform regions coarsely, with no training.

<div class="dg-title">Spend index resolution where keys differ</div>
<div class="dg-sub">Same number of summaries, placed by how mixed each region is.</div>

```mermaid
flowchart LR
  H["Past keys<br/><small>up to 128K</small>"] --> D["Measure spread<br/><small>how mixed a region is</small>"]
  D -->|mixed| F["Split finer<br/><small>more summaries</small>"]
  D -->|uniform| M["Merge<br/><small>fewer summaries</small>"]
  F --> R["Search<br/><small>then exact rerank</small>"]
  M --> R
  class H input
  class D loop
  class F,M core
  class R exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the decision, purple is indexing, green is retrieval.</div>

## Key findings

- At 128K, SCALE-64 cuts time to first token from 20.96 s (flat DeepSeek Sparse Attention) to 13.12 s, a 37.4% drop, with the same LongBench-v2 score (50.4).
- Against fixed-block hierarchical indexing (HISA-64), pooled RULER rises 65.6 to 83.5 and LongBench-v2 46.4 to 50.4.
- Decode time per token: 13.86 ms vs 15.07 ms for DSA.
- The recall gain is uneven: mixed regions gain, uniform ones lose a little. Coarser HISA-128 has an even lower first-token time (12.23 s).

## Relation to prior wiki

Adds to [attention mechanisms](../llms-foundation-models/attention-mechanisms.md) and [KV cache](kv-cache.md). Targets the indexing stage, not the attention operator itself.

## Source

[arXiv 2612.09048](https://arxiv.org/abs/2612.09048) (Qi et al., accepted ICLR 2027 per the author).
