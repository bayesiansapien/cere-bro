# Agents writing GPU kernels: one benchmark and one scaling law

**Date:** 2026-12-08
**Links:** [KACoBench](https://arxiv.org/abs/2612.05286) · [Trainium memory scaling](https://arxiv.org/abs/2612.04978)

## TL;DR

Giving a coding agent a small library of past verified kernels cut the tokens needed to solve the next one by about 2.9x. Two studies of agents writing the low-level code that runs models on accelerators. Most kernel benchmarks fix the algorithm and only test the code. And nobody had measured how much an agent's memory of past solutions saves.

<div class="dg-title">Past solutions make the next verified kernel cheaper</div>
<div class="dg-sub">The verifier is what makes the loop trustworthy.</div>

```mermaid
flowchart LR
  L["Solved kernels<br/><small>chosen by relevance score</small>"] --> A["Coding agent<br/><small>writes new kernel</small>"]
  A --> V["Formal verifier<br/><small>proves it correct</small>"]
  V -->|fails| A
  V -->|passes| O["Verified kernel<br/><small>added to library</small>"]
  O --> L
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class L input
  class A core
  class V loop
  class O exit
  linkStyle 2 stroke:#e03131,stroke-width:2px
  linkStyle 3 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is the example library, purple the agent, amber the check, green the kept result. Red is a retry.</div>

**What's the core novelty?**
KACoBench lets the agent change the algorithm and the kernel together. The Trainium study finds a rough power law between the number of relevant examples and the speedup.

**Key takeaways**
- KACoBench has 203 cases at model, module and operation level.
- Agents on five frontier models score 2.42 to 5.43 overall. The captured summary does not give the scale.
- On the Trainium task, curated examples cut output tokens about 2.9x, and the cheapest solve cost 52% less even counting the extra prompt.

**Gaps in the study**
We read DAIR's summaries and abstracts only. The scaling result is for one chip family and one verifier.

**Industrial implication**
Kernel porting to non-NVIDIA chips is the obvious payoff. A growing library of verified kernels becomes a cost advantage.

## Relation to prior wiki

- Adds a measured memory effect to the agent-written kernel thread.
- Concept page: [GPU kernels](gpu-kernels.md).

## Raw source

- [2026-12-08-000348-dair-academy.md](../../raw/dair/2026-12-08-000348-dair-academy.md)
