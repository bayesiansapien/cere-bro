# MFlashKV: full KV history on one SSD, index on one GPU

**TL;DR:** Qwen4-35B-A3B's sparse attention reads very few past blocks per step. MFlashKV keeps the whole KV cache on an NVMe drive and fetches pages three layers ahead.

<div class="dg-title">The full history lives on disk, the GPU holds only an index</div>
<div class="dg-sub">Each layer reads under 0.2% of saved blocks, so most of the cache can sit far away.</div>

```mermaid
flowchart LR
  Q["New token<br/><small>query arrives</small>"] --> I["Indexer<br/><small>scores saved blocks</small>"]
  I -->|picks pages| S["NVMe drive<br/><small>full KV history</small>"]
  S -->|fetch early| C["GPU page cache<br/><small>small shared pool</small>"]
  C --> A["Sparse attention<br/><small>reads few blocks</small>"]
  class Q,S input
  class I loop
  class C exit
  class A core
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is data, amber is the page selector, green is GPU memory, purple is the model layer.</div>

## Key findings

- 905 tok/s aggregate for 16 requests of 1M tokens each on one RTX 5090 (56.6 tok/s each).
- Up to 9.2x GPU-only SGLang at the same precision, and up to 57% above Basalt with 4-bit KV and speculation.
- Scores within one point of the original on four benchmarks.

## Gaps

Team-reported aggregate throughput after warmup. It relies on a model with sparse attention layers and a fine-tuned indexer.

## Relation to prior work

Extends the storage-tier line: [agentic inference needs a storage tier](../inference-efficiency/2026-12-21-agentic-inference-storage-tier.md).

Concept page: [kv-cache](kv-cache.md)

Source: [link](https://saladday1-qwen4-mflashkv.static.hf.space/). Raw: `raw/twitter/feed/`
