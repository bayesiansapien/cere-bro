# The 2KB Token: one shared code for every layer's KV cache

**Date:** 2026-12-25 · **Source:** [arXiv 2612.40502](https://arxiv.org/abs/2612.40502) · **Raw:** `raw/huggingface/2026-12-25-the-2kb-token-attending-directly-to-a-shared-cross-layer-kv.md`

**TL;DR.** All layers' keys and values for one token are compressed 64 to 72x into a single 2 KB int4 code, and a fused Triton kernel attends to the code without rebuilding keys or values.

<div class="dg-title">Every layer reads its own slice of one tiny code</div>
<div class="dg-sub">The cache is never unpacked back to full precision.</div>

```mermaid
flowchart LR
  A["Keys and values<br/><small>147 KB per token</small>"] --> E["Linear encoder<br/><small>trained offline, weights frozen</small>"]
  E -->|64-72x| C["Shared code<br/><small>2 KB, int4, per token</small>"]
  C --> S["Layer slice<br/><small>each layer reads part</small>"]
  S --> K["Fused kernel<br/><small>attends to code directly</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class A input
  class E core
  class C loop
  class S core
  class K exit
```

<div class="dg-legend">Blue is the original cache, purple is machinery, amber is the compressed state, green is the fast read.</div>

## Key claims

- On Qwen3-4B one token costs 147 KB in bf16; a 24 GB GPU holds only four concurrent 32k sequences.
- Each layer reads a depth-local cyclic slice, 2.67x less memory traffic than bf16.
- Linear encoder and decoder trained offline in a few hours on one GPU; model weights frozen.
- 98.8 to 99.3% of exact bf16 on 8-task LongBench; matches on 32k RULER needle retrieval.
- On a 24 GB L4: up to 64 concurrent 32k sequences, 2.0 to 5.25x peak throughput; with SnapKV, 1 KB per token.
- Gap: tested on 4B and 8B models only.

## Relation to prior work

Extends the compression line on the [KV cache concept page](kv-cache.md). It goes across layers where most prior methods compress each layer on its own, and it computes on the compressed form instead of decompressing.

## Links

[KV cache](kv-cache.md) · [ReSink](2026-12-25-resink-hybrid-attention-sinks.md)
