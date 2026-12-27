# LastKV: every layer reads one shared last-layer history

**TL;DR:** A standard transformer stores past keys and values (the saved attention state) separately in every layer. LastKV trains the model so all layers read the last layer's cache for finished chunks of text, cutting long-term cache storage toward 1/L for L layers.

<div class="dg-title">All layers read one shared history</div>
<div class="dg-sub">Only the current chunk keeps its own per-layer cache.</div>

```mermaid
flowchart LR
  P["Finished chunks<br/><small>older text</small>"] --> K["Last-layer KV<br/><small>one stored copy</small>"]
  K --> L["Every layer<br/><small>attends to it</small>"]
  C["Current chunk<br/><small>ordinary attention</small>"] --> L
  L --> O["Output<br/><small>about 10x less cache</small>"]
  L -->|appends| K
  class P,C input
  class K loop
  class L core
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is text, amber is the shared cache, purple is the model, green is the result.</div>

## Key findings

- Physical KV after prefill, 3B model: 36 GiB to 3.75 GiB. 760M: 18.0 to 1.875 GiB. 1.3B video model: 11.25 to 1.98 GiB.
- At 124M, RULER (long-context retrieval test) rises 16.52 to 20.05, but long-context tail loss is slightly worse (3.107 vs 3.087).
- At 760M, tail loss improves (2.556 vs 2.598) and RULER is a tie (34.3 vs 34.2).
- Training step time rises about 10 to 13% for the language models (760M: 2.91 to 3.28 s; 3B: 7.12 to 7.81 s).
- The 1.5B and 3B fixtures use matched random initialization to measure runtime only. Language quality is reported at 124M and 760M.
- It must be trained in. It is not a drop-in for existing weights. An 8B checkpoint and a vLLM path are released.
- Dense attention stays quadratic, and KV savings are not total GPU memory savings (authors' own caveats).

## Relation to prior wiki

Contrasts with [2KB Token](2026-12-25-2kb-token-shared-kv-code.md) (12-25), which also shares across layers but keeps weights frozen and compresses after the fact. LastKV changes the architecture. See [KV cache](kv-cache.md) and [looped transformers](../llms-foundation-models/looped-transformers.md), where cross-loop cache sharing is the same idea inside one block.

## Source

[Project page](https://zefan-cai.github.io/LastKV.github.io/) · [Code](https://github.com/Zefan-Cai/LastKV) (Cai et al., COLM 2026 efficient reasoning workshop). Surfaced via the X feed, 2026-12-27.
