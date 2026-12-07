# Semiconductor week 49: record billings, a dropped NAND fab, 3D DRAM pitches

**Sources:** [The Semiconductor Newsletter, Week 49](https://thesemiconductornewsletter.substack.com/p/week-49-2026) (headlines only; body is paid) · [3D DRAM post](https://x.com/not_ellington/status/2129719864965337513)

**TL;DR.** Equipment billings rose 45% to $48.84B and WSTS forecasts $1.8T (2026) and $2.6T (2027). Solidigm abandoned a proposed $45B New York NAND project. TSMC broke ground on a fifth Arizona fab with US investment listed at $265B. d-Matrix claims 10x HBM4 bandwidth per stack with 3D DRAM.

<div class="dg-title">Demand is booming while some capacity plans shrink</div>
<div class="dg-sub">Memory bandwidth and supply, not compute, set the limit here.</div>

```mermaid
flowchart LR
  D["AI demand<br/><small>decode and storage</small>"] --> E["Equipment billings<br/><small>record 48.84B dollars</small>"]
  D --> N["NAND plans<br/><small>45B project dropped</small>"]
  D --> M["3D DRAM<br/><small>stacked on logic</small>"]
  M --> B["Bandwidth claim<br/><small>10x per stack, vendor</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  class D input
  class E exit
  class N err
  class M core
  class B loop
```

<div class="dg-legend">Blue is demand, green is expansion, red is a withdrawal, purple a design response, amber an unverified claim.</div>

## How it relates to prior wiki pages
- Changes the picture in [memory squeeze and HBM lead times](2026-11-03-memory-squeeze-hbm-lead-times.md), which mentions Solidigm's plan.
- Concept pages: [memory hierarchy](memory-hierarchy.md), [compute economics](compute-economics.md).

## Gaps
Headline-level data. The 3D DRAM figure is a vendor claim relayed on social media.
