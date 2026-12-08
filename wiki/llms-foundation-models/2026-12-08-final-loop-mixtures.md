# Loop Deeper or Branch Wider? Final-Loop Mixtures

**Date:** 2026-12-08
**Links:** [Paper](https://arxiv.org/abs/2612.04683) (DAIR pick; summarized from DAIR's notes and the abstract)

## TL;DR

A looped model reuses one block of layers several times per token. Each extra loop helps less. This paper runs the last loop twice in parallel and mixes the two next-token predictions with a learned gate.

<div class="dg-title">Spend the extra pass sideways, not deeper</div>
<div class="dg-sub">Two branches run side by side, so they finish sooner than one more loop.</div>

```mermaid
flowchart LR
  H["Hidden state<br/><small>after earlier loops</small>"] --> A["Final loop A<br/><small>usual state</small>"]
  H --> B["Final loop B<br/><small>learned offset</small>"]
  A --> G["Gate<br/><small>mixes predictions</small>"]
  B --> G
  G --> O["Next token<br/><small>better on rare words</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class H input
  class A,B core
  class G loop
  class O exit
```

<div class="dg-legend">Blue is state, purple the two passes, amber the gate, green the output.</div>

## Key results

- From two to three loops, perplexity falls 4.9% at 150M parameters but 1.1% at 500M.
- The mixture wins 5 of 6 in-distribution and 6 of 6 out-of-distribution settings, same training cost as one more loop.
- 14% to 29% less time per token at batch size one than the deeper model, with the same KV cache.

## Gaps

Only 150M to 500M models on 10B tokens.

## Relation to prior wiki

- Concept page: [looped transformers](looped-transformers.md).

## Raw source

- [DAIR capture](../../raw/dair/2026-12-08-000348-dair-academy.md)
