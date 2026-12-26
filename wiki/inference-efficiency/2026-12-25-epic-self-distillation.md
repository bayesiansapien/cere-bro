# EpiC: self-distillation runs on the reflection gap

**Date:** 2026-12-25 · **Source:** [arXiv 2612.40749](https://arxiv.org/abs/2612.40749) · **Raw:** `raw/huggingface/2026-12-25-what-drives-on-policy-self-distillation-from-privileged-info.md`

**TL;DR.** In on-policy self-distillation, the difference in reflection between teacher and student contexts predicts the gain better than the solution content. EpiC builds a fixed target from that contrast with no reference answers or verifiers.

<div class="dg-title">The lesson is the gap between thinking and answering</div>
<div class="dg-sub">The teacher is the same frozen model in two moods.</div>

```mermaid
flowchart LR
  F["Frozen model<br/><small>one set of weights</small>"] --> D["Deliberate<br/><small>context invites reflection</small>"]
  F --> Q["Direct<br/><small>answer straight away</small>"]
  D --> C["Contrast<br/><small>static target</small>"]
  Q --> C
  C --> S["Student<br/><small>learns the difference</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class F input
  class D core
  class Q core
  class C loop
  class S exit
```

<div class="dg-legend">Blue is the source, purple is two views, amber is the target, green is the student.</div>

## Key claims

- Epistemic Contrast Law: the gap measured before training predicts the student after training.
- Single-context distillation stays capped by the teacher.
- Improves over base and standard self-distillation across 14 configurations, six models.
- Gap: the abstract gives no effect sizes.

## Relation to prior work

Adds to the [knowledge distillation page](knowledge-distillation.md): the [multi-teacher benchmark](2026-12-23-mopd-benchmark.md) found methods tie on single turns; EpiC says what signal the target should carry.

## Links

[Knowledge distillation](knowledge-distillation.md)
