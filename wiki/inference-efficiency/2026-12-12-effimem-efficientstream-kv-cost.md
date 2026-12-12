# EffiMem and EfficientStream: pay for visual history once

**TL;DR.** Two papers from the same HuggingFace day attack the KV cache (the stored attention keys and values that stop a model from re-reading its past) cost of agents that watch things. EffiMem decides how much fidelity each past screenshot deserves and when a rewrite is worth the cache invalidation. EfficientStream caches a video stream once, evicts old chunks only from attention layers in hybrid models, and parks them on disk. Sources: [EffiMem](https://huggingface.co/papers/2612.08451) (2612.08451), [EfficientStream](https://huggingface.co/papers/2612.17232) (2612.17232). Raw: `raw/huggingface/2026-12-11-effimem-*.md`, `raw/huggingface/2026-12-11-efficientstream-*.md`.

<div class="dg-title">Do not rebuild the context; decide what to keep and where it lives</div>
<div class="dg-sub">Both papers turn history into a priced resource: tokens, cache residency, recompute.</div>

```mermaid
flowchart LR
  H["History<br/><small>frames or screenshots</small>"] --> D["Decide<br/><small>fidelity vs rewrite cost</small>"]
  D -->|keep hot| K["KV cache<br/><small>stays resident</small>"]
  D -->|evict old| S["Disk<br/><small>no re-encoding later</small>"]
  D -->|compress| M["Low fidelity<br/><small>fewer memory tokens</small>"]
  S -->|question about past| K
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class H input
  class D loop
  class K core
  class S exit
  class M err
```

<div class="dg-legend">Blue is the raw history, amber is the keep/evict decision, purple is the live cache, green is cheap storage, red is the lossy path.</div>

## Numbers
- **EffiMem:** matches or beats full-history performance while cutting execution time 61 to 87% on AndroTMem-Bench and MMLongBench-Doc. Joint planning cuts memory tokens a further 50.2% and uncached compute 57.1%.
- **EfficientStream:** caching makes the 0.8B model 2.6x faster than rebuilding context on a GPU at comparable accuracy; timing correction lifts OVO-Timing F1 by 7.8%. Also runs on an iPhone 17 Pro.

## Relation to the wiki
- Continues the KV eviction thread from RefMem and AuthorityKV (12-11 digest): eviction as a repeated, priced decision.
- Hybrid-model detail (evict from attention layers only, leave state-space layers) connects to [KV eviction](2026-05-12-make-each-token-count-kv-eviction.md) work on hybrid architectures.
- Both are agent-memory papers first; neither tests a safety failure like AuthorityKV's instruction flip.

**Research angle.** Disk-backed KV for streams raises the same question as MFlashKV (12-11): what is the break-even between re-encoding and an SSD read as context grows?
