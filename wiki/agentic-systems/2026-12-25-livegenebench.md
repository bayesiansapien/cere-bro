# LiveGeneBench: agents on prospective human genetics discovery

**TL;DR:** 71 tasks from 2022 to 2026 discoveries, with reference data frozen before 2022. Cross-source confirmed (HF + Kurate).

<div class="dg-title">Ranking the right gene is not enough</div>
<div class="dg-sub">An agent passes only if the prediction and the mechanism both hold.</div>

```mermaid
flowchart LR
  I["Question<br/><small>blinded GWAS statistics</small>"] --> S["Sandbox<br/><small>pre-2022 data only</small>"]
  S --> A["Agent<br/><small>runs its own analysis</small>"]
  A --> R["Ranking<br/><small>deterministic score</small>"]
  A --> M["Mechanism<br/><small>evidence checked</small>"]
  R --> P["Pass<br/><small>best is 53.8 percent</small>"]
  M --> P
  class I,S input
  class A core
  class R,M loop
  class P exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the task setup, purple is the agent, amber is the two checks, green is the result.</div>

## Key findings

- Best of 16 systems (GPT-6.3-Astra) passes 53.8% of the 65 tasks needing prediction and mechanism.
- Compact open models trail a classical bioinformatics baseline on variant prioritization.
- Agents struggle to abstain and to avoid unproductive compute loops.

## Gaps

Kurate scores are all tied this week, so its rank carries no signal.

## Relation to prior work

Another agent benchmark where verification of the reasoning, not the answer, sets the ceiling.

Concept page: [agent-benchmarks](agent-benchmarks.md)

Source: [link](https://arxiv.org/abs/2612.34691). Raw: `raw/huggingface/2026-12-24-livegenebench-evaluating-autonomous-ai-agents-on-prospective.md`
