# ReSink: why KV eviction breaks hybrid models

**Date:** 2026-12-25 · **Source:** [arXiv 2612.32186](https://arxiv.org/abs/2612.32186) · **Raw:** `raw/huggingface/2026-12-25-resink-why-retaining-recurrent-state-breaks-attention-sinks.md`

**TL;DR.** Hybrid (linear recurrence plus attention) models fall into repetition loops when old KV entries are evicted but recurrent state is kept, because the kept state destroys the attention sink. Running only the boundary token from a zero linear state restores it.

<div class="dg-title">Only the first token after the cut forgets the past</div>
<div class="dg-sub">Feeding one token a zero state rebuilds the sink that eviction destroyed.</div>

```mermaid
flowchart LR
  H["Long history<br/><small>old KV entries</small>"] --> V["Evict old KV<br/><small>recurrent state kept</small>"]
  V -->|naive| X["Sink erased<br/><small>model starts repeating</small>"]
  V -->|fix| R["ReSink<br/><small>boundary token, zero state</small>"]
  R --> O["Stable output<br/><small>loop free to 1M</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class H input
  class V loop
  class X err
  class R core
  class O exit
```

<div class="dg-legend">Blue is input, amber is eviction, red is the failure, purple is the fix, green is the result.</div>

## Key claims

- Across nine hybrid families, a zero initial linear state turns any boundary token into a sink (a shared key with a non-zero value).
- Zero-value virtual sinks that work on pure Transformers still drift in hybrids.
- ReSink is training-free, uses no extra KV slots, adds under 0.7% latency.
- Stable and loop-free to 1M tokens across seven eviction policies; works in unmodified vLLM and SGLang.
- Gap: the abstract gives no goodput numbers.

## Relation to prior work

Qualifies a common assumption on the [KV cache page](kv-cache.md): eviction policies tuned on pure Transformers do not transfer safely to hybrid stacks such as [Ling-3.3-flash](../llms-foundation-models/2026-12-24-ling-33-flash.md).

## Links

[KV cache](kv-cache.md)
