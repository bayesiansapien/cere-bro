# Encore and Depth-MOPD: cheaper on-policy distillation

**TL;DR.** Encore reuses rollout batches; Depth-MOPD supervises selected intermediate layers from several teachers.

<div class="dg-title">Save sampling and save compute</div>
<div class="dg-sub">Two independent levers.</div>

```mermaid
flowchart LR
  S["Rollouts"] --> T["Teachers"]
  T --> E["Reuse<br/><small>clipped</small>"]
  T --> D["Layer select<br/><small>high loss</small>"]
  E --> U["Student"]
  D --> U
  class S input
  class T core
  class E,D loop
  class U exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- Encore (2612.20324): 2 to 8 passes, up to 4.4x faster, same math accuracy, two 1.7B students; gradient cosine 0.98; plain repetition overshoots; RL does not tolerate reuse.
- Depth-MOPD (2612.28238): about 90% of base-to-specialist gap closed, 8.2 to 14.5 points over domain-routed MOPD, 39.7% less compute than full-depth.

## Relation to prior wiki

Updates [knowledge distillation](knowledge-distillation.md).

## Source

[Encore](https://arxiv.org/abs/2612.20324), [Depth-MOPD](https://arxiv.org/abs/2612.28238).
