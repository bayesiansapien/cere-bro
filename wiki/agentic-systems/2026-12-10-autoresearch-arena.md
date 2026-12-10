# AutoResearch Arena: auditing research agents

**TL;DR.** One audited run made a sensitivity claim it had not supported, and changed its final estimator with no recorded retest.

**Source:** [Paper](https://arxiv.org/abs/2612.10395) · [raw](../../raw/huggingface/2026-12-09-autoresearch-arena-an-evidence-linked-benchmark-for-auto-res.md)

<div class="dg-title">The score and the process are audited separately</div>
<div class="dg-sub">A good final number can hide an unsupported claim.</div>

```mermaid
flowchart LR
  T["Research task<br/><small>shared specification</small>"] --> A["Agent framework<br/><small>native workflow</small>"]
  A --> S["Final score<br/><small>logged measurements</small>"]
  A --> P["Process audit<br/><small>plans, traces, reports</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T input
  class A core
  class P loop
  class S exit
```

<div class="dg-legend">Blue is the task, purple is the agent, amber is the audit, green is the score.</div>

## Relation to prior wiki

Adds process audits to the verification theme in [agent harness engineering](agent-harness-engineering.md).

**What is it about?**
A benchmark where agents carry out computational research from start to finish.

**What problem does it solve?**
Most tests compare against a fixed baseline and force one workflow on every agent.

**What's the core novelty?**
Each framework keeps its own workflow, and the evidence behind its result is graded on six dimensions.

**Key takeaways**
- Seven frameworks and four model setups gave valid scores in 125 of 140 conditions.
- The best framework changed with the task and the model.
- Trajectory metrics depended on logging choices, and two AI judges agreed unevenly.

**Gaps in the study**
Only five tasks. The judges are themselves a source of noise.

**Industrial implication**
Check an agent's research log, not only its headline number.
