# Merge the experts first, then distill for 25 steps

**TL;DR:** A two-minute weight average does most of the work that a long distillation run was doing. Multi-teacher distillation trains one small student to copy several specialist teachers. The usual student starts from a supervised fine-tune and learns slowly.

<div class="dg-title">Most of the training is replaced by one cheap merge</div>
<div class="dg-sub">Start the student from the combined expert weights, then distill only where it lags.</div>

```mermaid
flowchart LR
  E["Domain experts<br/><small>separate trained models</small>"] --> M["Weight merge<br/><small>under two minutes</small>"]
  M --> S["Student<br/><small>starts from merge</small>"]
  M --> G["Reference copy<br/><small>shows its strengths</small>"]
  E --> D["Distill<br/><small>short, 25 steps</small>"]
  S --> D
  G --> D
  D --> O["One model<br/><small>keeps expert skill</small>"]
  class E input
  class M,D loop
  class S,G core
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the experts, amber is a training step, purple is a model copy, green is the result.</div>

## Source
[Paper](https://arxiv.org/abs/2612.28478) · arXiv 2612.28478, via X
Raw capture: `raw/twitter/feed/2026-12-20-evening-210004-ranked.json` (local)

## Problem
Convergence is slow and the student often ends below its teachers.

## Approach
Start the student from the merged expert weights (their parameter changes combined). Then keep a frozen copy of that merge as a reference. The student is pushed only where it lags, and is penalised less on answers already verified correct.

## Findings
- 25 steps of ordinary distillation from the merge beat fully trained baselines.
- That is 8x and 4x fewer steps than Open-MOPD and IM-MOPD (two earlier multi-teacher methods).
- Against 100 steps from the usual start, the authors measure 4.1x less wall-clock time.
- Mean recovery of expert performance is 102.49% and 99.96%, up 14.31 and 11.02 points.

## Limits
Small models only: SmolLM3-3B and Qwen3-4B. Merging needs experts that share one base model and architecture.

## Why it matters
Teams consolidating domain fine-tunes should try a merge before paying for distillation. It is a cheap baseline that any new method now has to beat.

## Relation to prior pages
Extends Together's multi-teacher on-policy distillation (12-17, several specialist teachers feeding one student) by changing the starting point. See [knowledge distillation](knowledge-distillation.md).
