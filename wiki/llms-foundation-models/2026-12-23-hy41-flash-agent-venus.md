# Hy4.1 Flash and Agent-Venus: small active models built for agents

**TL;DR.** Tencent released Hy4.1 Flash, a 220B open model with about 12B active parameters, a lookup-table memory and a built-in drafter. Ant released Agent-Venus, 125B and 35B agent models under Apache 2.0. Both sell cost per task rather than peak score.

<div class="dg-title">Only a sliver of Hy4.1 Flash runs per token</div>
<div class="dg-sub">Most of the 220B parameters sit in lookup tables or idle experts.</div>

```mermaid
flowchart LR
  T["Tokens<br/><small>up to 1M context</small>"] --> A["Sparse attention<br/><small>mixed with 512-token window</small>"]
  E["Engram table<br/><small>63.5B lookup parameters</small>"] --> X["Expert layers<br/><small>16 of 512 run</small>"]
  A --> X
  X --> D["Built-in drafter<br/><small>0.85B, shares KV cache</small>"]
  D --> O["Output<br/><small>about 12B active</small>"]
  class T,E input
  class A,X core
  class D loop
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input and stored lookups, purple is the main model, amber is the drafter, green is output.</div>

## Hy4.1 Flash (Tencent, custom licence)
- 220B total. 63.5B of that is Engram, an n-gram lookup table that adds knowledge without adding computation.
- 1M context. Sparse attention and a 512-token sliding window alternate at 1 to 3.
- 16 of 512 experts run per token. A 0.85B drafter reuses the main model's KV cache. An INT4 version ships too.
- OSWorld 2.1 (computer use): 74.9%, up 6.8 points, at the same price as Hy4 Flash.
- Arena lists $0.07 and $0.28 per million input and output tokens, and a median of $0.06 per task, the lowest among the top 15 open models. It ranks sixth among open models in coding and 36th overall.
- No detailed safety card was captured.

## Agent-Venus (Ant, Apache 2.0)
- 125B-A6B leads outright on 17 of 20 agent benchmarks against five open Flash models, with a mean of 68.2 against 64.7 for DeepSeek-V4.1-Flash.
- On VisBrowse it scores 61.7% with 81.4% fewer generated tokens.
- Caveat: OR-Bench compliance falls to 39.7, meaning it refuses many harmless requests. All numbers are self-reported.

## Relation to prior wiki
Continues [conditional memory embeddings](../inference-efficiency/conditional-memory-embeddings.md) (lookup memory as a cheap substitute for active weights). The shared-cache drafter matches the [speculative decoding](../inference-efficiency/speculative-decoding.md) trend of dropping the drafter's own cache.

## Source
[Hy4.1 Flash](https://huggingface.co/tencent/Hy4.1-flash) · [Agent-Venus 125B](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B) · [Arena post](https://x.com/arena/status/2135962149453189365) · raw: `raw/labs/2026-12-24-103338-labs.md`, `raw/labs/2026-12-23-180222-labs.md`
