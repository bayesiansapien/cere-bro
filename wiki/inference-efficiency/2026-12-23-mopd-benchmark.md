# Multi-teacher distillation: nine of ten methods tie, until the task has many turns (2612.36522)

**TL;DR.** A controlled comparison of ten ways to merge six specialist teachers into one student by on-policy distillation (the student writes, a teacher scores each token). The plain method is already near the teachers. Nine of the ten look identical on single-turn tests, then spread by 9.6 points on agent tasks.

<div class="dg-title">Six teachers, one student, and a failure you only see over many turns</div>
<div class="dg-sub">Nine of ten methods look the same on single-turn tests.</div>

```mermaid
flowchart LR
  T["Six teachers<br/><small>one per domain</small>"] --> L["Distillation loop<br/><small>student writes, teacher scores</small>"]
  S["Student<br/><small>2B, 4B or 9B</small>"] --> L
  L --> M["Merged student<br/><small>one model, six skills</small>"]
  M -->|"one turn"| A["Math, code, instructions<br/><small>0.26-point spread</small>"]
  M -->|"many turns"| B["Agent tasks<br/><small>9.6-point spread</small>"]
  class T,S input
  class L loop
  class M core
  class A exit
  class B err
  linkStyle 3 stroke:#2f9e44,stroke-width:2px
  linkStyle 4 stroke:#e03131,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is training, purple is the result, green is the test that hides the gap, red is the test that shows it.</div>

## Results
- 2B, 4B and 9B students, 14 benchmarks, 450 checkpoint evaluations, 12,915.4 TPU-hours.
- **Single turn:** three-scale means span 0.26 points across all methods except MOPD-Router.
- **Agent tasks** (ALFWorld, WebShop, Search-QA): the same nine methods span 9.6 points, from 47.05% (vOPD) to 56.65%. Including MOPD-Router (40.55%), the paper reports 16.10.
- **Collapse is sudden.** The 2B EOPD student reached 84.52% on WebShop at step 80 and scored 0.00% at step 300, because it stopped writing required brackets.
- **Candidate support matters.** Training only on the teacher's top tokens left the 2B student at 12.25% on Search-QA, below its untrained 13.74%. Using the student's own top tokens gave 32.54%.
- **Speed differs.** AOPD learns fastest over the run but ranks fifth at the end.

## Gaps
2B to 9B only, with a cyclic one-domain-at-a-time schedule. Industrial runs mix domains in each batch at over 100B parameters.

## Relation to prior wiki
- **Confirms** [LACE](2026-12-21-agentic-cost-low-rank-compression.md) (12-21, low-rank compression looks fine in one turn and breaks agents). Two different compression families now fail the same way.
- **Complements** [Merge Once, Then Distill](2026-12-21-merge-once-then-distill.md) (12-21, the starting weights matter more than the distillation loop).
- Concept page: [knowledge distillation](knowledge-distillation.md).

## Source
[arXiv 2612.36522](https://arxiv.org/abs/2612.36522) · raw: HuggingFace daily papers, `raw/huggingface/2026-12-23-benchmarking-multi-teacher-on-policy-distillation-for-practi.md`
