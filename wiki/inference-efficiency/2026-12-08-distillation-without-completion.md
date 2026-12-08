# Distillation Without Completion: stop waiting for full answers

**Date:** 2026-12-08
**Links:** [Paper](https://arxiv.org/abs/2612.07748) · [Code](https://github.com/dwe-lab/DWC)

## TL;DR

A student model can learn from a teacher on half-finished answers, using 16 candidate words per step. On-policy distillation trains a small model on its own answers, with a larger model grading each step. This paper makes that loop cheaper. Standard training compares all of the roughly 152,000 vocabulary entries at every token. It also waits for the longest answer to finish. In the authors' run, only 36% of the time went to actually updating the student.

<div class="dg-title">Update on short windows, not on finished answers</div>
<div class="dg-sub">Two shortcuts: fewer candidate words, and no waiting for the longest answer.</div>

```mermaid
flowchart LR
  P["Prompts<br/><small>math problems</small>"] --> A["Student writes<br/><small>one short window</small>"]
  A --> C["16 candidates<br/><small>sampled by student</small>"]
  C --> T["Teacher scores<br/><small>only those words</small>"]
  T --> U["Update student<br/><small>without full answer</small>"]
  U -->|next window| A
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class P input
  class A,T core
  class C loop
  class U exit
  linkStyle 4 stroke:#f08c00,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple a model pass, amber the shortcut, green the weight update. The amber arrow is the loop.</div>

**What's the core novelty?**
Grade only a small set of words the student itself sampled. Train on fixed-length windows, and reuse the earlier text for extra supervision. Weight syncs are timed so cached state is never rebuilt.

**Key takeaways**
- Training time fell from 5.36 to 3.32 hours on one H100, 1.61x faster.
- Supervised tokens per GPU-second rose 29.1%.
- Average score on six math tests rose from 53.41% to 55.02%.
- Another baseline the paper compares, STOPD, finished sooner at 3.06 hours but trained on fewer tokens and scored lower, 51.75%.

**Gaps in the study**
One pair of small models (4B teaching 1.7B), math only, one GPU. No test on long agent tasks, where cutting answers early could matter more.

**Industrial implication**
If it holds at scale, distilling a cheap reasoning model gets materially cheaper. It also fits the multi-GPU setups most teams already use for reinforcement learning.

## Relation to prior wiki

- Same drive as earlier work showing most on-policy distillation tokens or vocabulary rows carry little signal.
- Concept page: [knowledge distillation](knowledge-distillation.md).

## Raw source

- [2026-12-08-cs-lg.md](../../raw/kurate/2026-12-08-cs-lg.md)
