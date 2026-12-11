# Xiaomi loops a 700B model (MiMiMo)

[Source](https://arxiv.org/abs/2612.13385) · [Raw](../../raw/huggingface/2026-12-10-scaling-looped-language-models-regularization-and-efficiency.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** A second pass through 22 layers adds 0.74% parameters and matches a copy of those layers that adds 38%. A looped model runs some layers more than once with the same weights. That adds computing depth without adding much memory. This is the first controlled test at about 700B parameters, on a mixture-of-experts model (only some sub-networks run per token).

<div class="dg-title">Same layers twice, but with separate experts shared across passes</div>
<div class="dg-sub">The loop repeats a whole block. Only the expert sub-networks are tied between the two passes.</div>

```mermaid
flowchart LR
T["Token<br/><small>enters decoder</small>"] --> P1["First pass<br/><small>22-layer block</small>"]
  P1 --> P2["Second pass<br/><small>same block again</small>"]
  E["Expert weights<br/><small>one shared set</small>"] --> P1
  E --> P2
  P2 --> O["Output<br/><small>fewer tokens per task</small>"]
  class T input
  class P1,P2 core
  class E loop
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is a pass through the layers, amber is the shared experts, green is the result.</div>

## Key points

- Lowest validation and held-out loss of all models, and equal to the 38%-bigger version on three agent benchmarks.
- Pass rates 8.5 to 20.9 points above the unlooped model, with 11% to 36% fewer generated tokens per rollout.
- On heavily repeated data the loop ends with higher training loss but 11% lower validation loss.

## Mechanism

Three loop designs are compared against the unlooped model and against a version where the second pass has its own weights. The best shares only the experts between passes.

## Relation to prior pages

- Replaces the secondhand report in the 12-10 digest with the primary paper.
- Tension with LoopTitan (12-02), which found that matched non-looped controls kept all of a looped recipe's gain.

## Gaps

The extra pass still costs compute per token, and the paper compares at fine-tuning time. A matched-shape control of the kind LoopTitan (12-02) ran is not the same as upcycling.

## Related

[looped-transformers](looped-transformers.md)
