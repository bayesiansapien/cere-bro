# Agent teams: more workers rarely means more progress

**Source:** DAIR Academy picks and The Decoder · [Paper](https://arxiv.org/abs/2612.31265) · [Raw](../../raw/dair/2026-12-31-011546-dair-academy.md)

**TL;DR:** Four studies ask when a second agent pays off. The answer depends on how work is owned, not on how much agents talk. A swarm is several coding agents working on one job. These studies measure when that beats one agent, and what it costs.

<div class="dg-title">Spawn on demand, and give every worker an owner's rule</div>
<div class="dg-sub">Parallel work only compounds when results are integrated.</div>

```mermaid
flowchart LR
  T["Task<br/><small>code or research</small>"] --> A["Lead agent<br/><small>starts alone</small>"]
  A -->|gap found| S["Spawn worker<br/><small>only when needed</small>"]
  S --> W["Shared workspace<br/><small>clear ownership</small>"]
  A --> W
  W --> R["Result<br/><small>cheaper, more tests pass</small>"]
  S -->|no owner| X["Competing files<br/><small>work thrown away</small>"]
  class T input
  class A,S core
  class W loop
  class R exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the task, purple is an agent, amber is coordination, green is the gain, red is waste.</div>

**What is it about?**
A swarm is several coding agents working on one job. These studies measure when that beats one agent, and what it costs.

**What problem does it solve?**
Teams add agents hoping for better results, and pay several times more tokens without knowing if anything improved.

**What's the core novelty?**
Salesforce separates messaging, shared files and result merging and tests each. Microsoft lets any agent recruit a teammate when it spots a gap. Scalable Worlds tests whether agents choose to delegate when it helps.

**Key takeaways**
- Salesforce ([paper](https://arxiv.org/abs/2612.31265)): agents check each other in under 9% of tasks and write competing files in up to 77%. A shared workspace lifts scores up to 2x. Ownership and stopping rules cut tokens by more than a third.
- Microsoft SMAT ([The Decoder](https://the-decoder.com/ai-coding-agents-work-better-and-cheaper-when-you-fire-their-boss-microsoft-tests-suggest/)): flexible teams pass 73% of tests against 64% for fixed teams, at just over 40% less cost.
- Solo or Spawn ([paper](https://arxiv.org/abs/2612.41716)): for each of five systems there is a task where another choice cuts time or cost at least in half.
- A cost audit ([paper](https://arxiv.org/abs/2612.40969)): three-agent consensus costs 3.5 to 4.5x one call, with no reliable accuracy gain.

**Gaps in the study**
These are different benchmarks and models, so the numbers do not compare directly. The swarm study stops at eight workers.

**Industrial implication**
Treat spawning as a routing decision with a price. A fixed team size is the thing to remove first.

**Relation to prior wiki pages**
Consistent with the multi-agent concept page and the 12-19 compaction study (single versus multi-agent). RSIBench (12-25, agents editing their own harness) showed the harness can carry gains that extra agents do not.
