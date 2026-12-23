# StrideKV: retrieve KV cache every second step (2612.35527)

**TL;DR.** Long-context decoding often keeps the full KV cache in CPU memory and pulls a small, query-relevant slice onto the GPU each step. At 60K context that selection and loading can eat 77.1% of the critical path. StrideKV retrieves on a fixed schedule (every s steps, s=2 in the paper), shared by the whole batch, and reuses the GPU-resident slice in between. It matches ShadowKV accuracy within 0.6 points and lifts A100 decode throughput 34.4 to 66.0%.

<div class="dg-title">One retrieval clock for the whole batch</div>
<div class="dg-sub">Fixed stride removes the per-request correction storms that adaptive reuse creates at large batch sizes.</div>

```mermaid
flowchart LR
  C["CPU KV store<br/><small>full cache, all requests</small>"] --> R["Retrieve step<br/><small>top-k by current query</small>"]
  R --> W["GPU working set<br/><small>small slice per request</small>"]
  W --> D["Decode step<br/><small>attend to working set</small>"]
  D -->|"every s steps"| R
  D -->|"in between"| W
  D --> O["Tokens<br/><small>throughput +34 to 66%</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class C input
  class R loop
  class W,D core
  class O exit
```

<div class="dg-legend">Blue is the offloaded cache, amber is the retrieval gate, purple is GPU-side work, green is the result.</div>

## Key findings
- Adaptive reuse (retrieve only when the query shifts) breaks at batch scale. Corrections are unaligned across requests, so the batch-level correction rate climbs from 13.98% (B=1) to 83.50% (B=32) at 15K in a ShadowKV port, and 15.87% to 88.97% at 60K in FreeKV.
- FreeKV's speculative recall overlap collapses from 71.50% (B=1) to 3.60% (B=32), leaving 96.40% of recall on the critical path.
- Adjacent decode steps select largely the same tokens. Retrieving every other step matches per-step top-1 predictions on 99.4% of steps.
- Across four models on 128K RULER and LongBench v2, StrideKV beats same-backend adaptations of LServe, TokenSelect, RefreshKV and FreeKV by 4.5 to 26.2x at 60K, B=48.

## Relation to the wiki
- Extends [KV cache](kv-cache.md): a scheduling answer, not a compression answer. It cuts how often data moves, where eviction work like [Make Each Token Count](2026-05-12-make-each-token-count-kv-eviction.md) cuts what is stored.
- Complements [Prefix-Cache Thrashing](2026-12-19-prefix-cache-thrashing.md) (12-19, agent serving collapses without admission control) as another batch-scale failure that only appears at B in the tens.
- Same family as [ESPA](2026-12-19-espa-hierarchical-expert-cache.md) (hierarchical expert cache): keep the big store cold, make the hot set predictable.

## Research angle
- Does a fixed stride survive topic shifts (tool outputs, long-document jumps)? 99.4% agreement is an average over benchmarks, and the miss cases may be exactly the hard ones.
- Could stride adapt per layer or per head while staying batch-aligned?
- Only A100 numbers. Hopper and Blackwell have different host-to-GPU bandwidth, so the win may shrink or grow.

Source: [HuggingFace](https://huggingface.co/papers/2612.35527) · [arXiv](https://arxiv.org/abs/2612.35527) · raw: `raw/huggingface/2026-12-22-stridekv-accelerating-batched-long-context-decoding-via-peri.md`
