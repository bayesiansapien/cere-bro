# Looped models: shared KV cache and loop pruning (2026-12-17)

**TL;DR.** A looped transformer reuses the same blocks over several loops, so weights stay small but the KV cache still grows per loop. IBM and Cornell's looped prediction transformer (LPT) builds one cache in loop 1 and lets later loops read it plus a 64-token local window. It cut context memory 2 to nearly 5x and improved perplexity. CoreWeave's pruning study (secondhand via X) shows loops are not interchangeable: dropping late loops is nearly free, skipping a block inside late loops is not.

<div class="dg-title">Loop one writes the memory, later loops only read it</div>
<div class="dg-sub">Shared KV is the saving. The local window is what each later loop adds.</div>

```mermaid
flowchart LR
  T["Tokens<br/><small>input sequence</small>"] --> L1["Loop 1<br/><small>builds full KV cache</small>"]
  L1 --> KV["Shared KV cache<br/><small>written once</small>"]
  KV --> L2["Loops 2 to N<br/><small>read shared cache</small>"]
  W["Local window<br/><small>last 64 tokens only</small>"] --> L2
  L2 --> P["Prediction<br/><small>refined each loop</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T,W input
  class L1,L2 core
  class KV loop
  class P exit
```

<div class="dg-legend">Blue is input, purple is the repeated block, amber is the shared memory, green is the output.</div>

## Key findings
- LPT: 2 to nearly 5x less context memory than a standard looped transformer. Perplexity kept improving through at least 5 loops, where the standard looped model stalled after 3 ([IBM](https://research.ibm.com/blog/what-if-sharing-memory-could-make-ai-smarter)).
- In hybrids with linear-attention layers, LPT used 2 to 4x less context memory than the hybrid looped baseline and at 5 loops beat a same-size transformer with over 75% less cache.
- Later loops attend more to the shared cache than to their own window. Blocking the shared path in training raised perplexity and some runs failed, which IBM reads as a gradient highway.
- CoreWeave, "The Cost of Pruning Looped Language Models" ([thread](https://x.com/vtaohu/status/2133182322723762442)): Huginn (4 blocks, 32 loops) loses about 0.1 points when the last 8 loops are dropped, but 18.87 points when one block is skipped in the last 8 loops. Ouro-1.4B loses 0.5 points to early exit at 3 of 4 loops and 24.3 to removing 6 layers per loop.
- Berkeley AI Research posted a method combining speculation along the loop, motivated by "every loop adds KV cache and per-loop latency" (thread truncated in capture).

## Relation to prior wiki
Extends [looped-transformers](looped-transformers.md) (12-08 final-loop mixtures, 12-10 and 12-11 looped 700B and MixLoop notes): the 12-11 notes optimized parameters and throughput, this one attacks cache memory. Connects to [kv-cache](../inference-efficiency/kv-cache.md) and [model-pruning-sparsity](../inference-efficiency/model-pruning-sparsity.md).

## Research angle
Do LPT's first-loop cache and CoreWeave's "prune whole late loops" rule compose? An LPT could drop late loops cheaply because they only read.
