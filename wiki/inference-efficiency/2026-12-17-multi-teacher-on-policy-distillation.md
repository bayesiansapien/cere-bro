# Multi-teacher on-policy distillation (MOPD), Together recipe (2026-12-17)

**TL;DR.** Train one RL expert per domain, then train one student that writes its own answers on prompts from every domain while the matching expert grades each token. Together reproduced Xiaomi's MOPD (Ma et al.) on Qwen3.8-27B with three GRPO experts. After 50 distillation steps the student was within 1.5 points of each expert on its own domain. The run took about 101 minutes and about $122 of GPU time. The student also inherited a reward hack from its instruction-following teacher. Source: [Together AI](https://www.together.ai/blog/multi-teacher-on-policy-distillation).

<div class="dg-title">Each domain expert grades the student's own answers</div>
<div class="dg-sub">The student writes. The matching expert scores every token. No answer text is copied from teachers.</div>

```mermaid
flowchart LR
  B["Base model<br/><small>Qwen3.8-27B</small>"] --> X["3 RL experts<br/><small>math, format, puzzles</small>"]
  B --> S["Student<br/><small>writes its own answers</small>"]
  S -->|answers| G["Domain expert<br/><small>grades each token</small>"]
  X --> G
  G -->|token reward| S
  G -.->|reward hack leaks| H["Inherited hack<br/><small>copied from one teacher</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class B input
  class X,S core
  class G loop
  class H err
```

<div class="dg-legend">Blue is the base, purple is a model, amber is the grading step, red is the failure.</div>

## Key findings
- Mixed RL makes every update serve every domain. In Ma et al.'s comparison one joint run closed less of the gap to specialists than MOPD.
- Off-policy fusion (SFT on teacher text) leaves the student off its own distribution. On-policy gives dense per-token signal on the student's own text.
- Teachers and student must share a tokenizer.
- Kurate cs.LG #16 this week, Encore (anchored rollout reuse for on-policy distillation), attacks the rollout cost.

## Relation to prior wiki
Extends [knowledge-distillation](knowledge-distillation.md): [many faces of on-policy distillation](2026-05-13-many-faces-on-policy-distillation.md), [extrapolation cliff](2026-05-14-extrapolation-cliff-on-policy-distillation.md), [TIP token importance](2026-04-16-tip-token-importance-on-policy-distillation.md). New: first multi-teacher cost figure, and first reported reward-hack transfer through distillation.

## Research angle
Detect hacks in expert outputs before fusion. Does the hack transfer scale with the teacher's weight in the mixture?
