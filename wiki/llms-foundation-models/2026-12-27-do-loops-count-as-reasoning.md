# Do loops count as reasoning steps? (2612.25599)

**TL;DR:** In open-weight looped language models (one block of layers run repeatedly), later loops mostly sharpen the prediction already on top. At matched compute a longer written chain of thought beats more loops.

<div class="dg-title">Later loops mostly sharpen the first guess</div>
<div class="dg-sub">The top-ranked token is usually set early.</div>

```mermaid
flowchart LR
  Q["Prompt<br/><small>the question</small>"] --> E["Early loops<br/><small>guess forms</small>"]
  E --> L["Later loops<br/><small>raise its probability</small>"]
  L --> A["Answer<br/><small>gains flatten</small>"]
  E -->|draft| S["Speculative decode<br/><small>lower latency</small>"]
  L -->|share| K["One loop's cache<br/><small>more throughput</small>"]
  class Q input
  class E core
  class L loop
  class A,S,K exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the early pass, amber is repetition, green is what you gain.</div>

## Key findings

- A later loop keeps the top token and raises its probability for 42% to 68% of generated tokens, and replaces it for 3% to 22%.
- Reasoning accuracy stops improving near the default loop count.
- At matched compute, extending the chain of thought beats adding loops.
- Loops still help when reasoning length is capped: fewer tokens at the same accuracy.
- Drafting from early loops cuts latency. A shared-cache attention kernel raised the combined throughput of drafting plus sharing by 28% to 55% on the Inkling models at unchanged concurrency.
- Limits: open-weight models only, tasks are multi-hop fact questions and math.

## Relation to prior wiki

Extends [looped transformers](looped-transformers.md). Agrees with SMELT (09-02, two loops is the sweet spot) on diminishing returns. In tension with Dory 2.0 (12-23, a released 4B model whose vendor reports AIME25 rising 74.8% to 94.6% from one to four loops). Related: [LoopMax](../inference-efficiency/2026-12-09-loopmax-looped-speculative-decoding.md) (12-09, drafting from the final-loop cache).

## Source

[arXiv 2612.25599](https://arxiv.org/abs/2612.25599) (Zhu, Jin, Huang, You).
