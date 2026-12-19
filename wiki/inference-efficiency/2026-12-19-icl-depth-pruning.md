# ICL-based depth pruning (2612.29360)

**TL;DR.** Choose which blocks to remove by how much in-context learning ability survives.

<div class="dg-title">Probe learning, not damage</div>
<div class="dg-sub">A proxy for repairability.</div>

```mermaid
flowchart LR
  C["Candidate cut"] --> P["ICL probe"]
  P --> B["Pick set"]
  B --> R["Repair"]
  class C input
  class P,R core
  class B exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- 1.6K prune-and-repair runs, five LMs: layer set matters far more than the published criterion.
- Best five-model average at 25% removal, beating brief fine-tuning of every candidate.
- No position is safe on every backbone; in VLMs the tower budget split matters.

## Relation to prior wiki

Updates [pruning and sparsity](model-pruning-sparsity.md).

## Source

[arXiv 2612.29360](https://arxiv.org/abs/2612.29360).
