# Off-Policy Hindsight Distillation (OPHD)

**TL;DR.** A later checkpoint of the same RL run can teach the student, because it has already seen the batches the student is replaying.

**Source:** [Paper](https://arxiv.org/abs/2612.08251) · [Thread](https://x.com/yashpandya96/status/2130536823902568511) · [raw](../../raw/huggingface/2026-12-09-off-policy-hindsight-distillation.md)

<div class="dg-title">One GRPO run produces both the teacher and the dense signal</div>
<div class="dg-sub">The student never generates its own rollouts. It replays the teacher's.</div>

```mermaid
flowchart LR
  T["Teacher<br/><small>trains with GRPO</small>"] --> B["Rollout batches<br/><small>stored in order</small>"]
  T --> F["Frozen checkpoint<br/><small>look-ahead teacher</small>"]
  B --> S["Student<br/><small>replays, reweighted</small>"]
  F --> A["Token scores<br/><small>bounded, normalized advantage</small>"]
  A --> S
  S --> O["Better student<br/><small>near GRPO cost</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class B input
  class T,S core
  class F,A loop
  class O exit
```

<div class="dg-legend">Blue is stored data, purple is a model in training, amber is the per-token scoring, green is the result.</div>

## Relation to prior wiki

Extends the on-policy distillation line, e.g. [hindsight hybrid self-distillation](2026-07-22-h2sd-hybrid-hindsight-self-distillation.md). See [knowledge distillation](knowledge-distillation.md).

**What is it about?**
GRPO is a common RL method that rewards a whole answer. On-policy distillation (OPD) instead scores every token using a stronger teacher's probabilities. OPHD gets the second kind of signal at close to the first kind's cost.

**What problem does it solve?**
OPD needs a teacher trained separately and a second set of student rollouts. That roughly doubles training cost.

**What's the core novelty?**
The student replays the teacher's batches, with importance weighting (a correction for learning from another model's data). A frozen later checkpoint of the teacher scores each token.

**Key takeaways**
- On Qwen3-8B across three domains, the multi-teacher version beats GRPO by 3.2 points (9% relative).
- It beats multi-teacher OPD by 2.0 points and runs 1.7x faster than it, per the author.
- The token score can train the student alone or shape the task reward without flipping its sign.

**Gaps in the study**
Teacher and student are both Qwen3-8B scale. It is untested whether this holds when you want a much smaller student, which is the usual reason to distill.

**Industrial implication**
Dense teaching signal stops being a luxury of teams with spare teacher runs.

**Research angle.** Distillation had a crowded day. Not All Teachers Are Reachable ([paper](https://arxiv.org/abs/2612.11322)) shows a Qwen3-1.7B student fits its own RL teacher (0.98 top-16 token overlap) but stalls near 0.75 with 4B or 8B teachers. [ECOS](https://arxiv.org/abs/2612.09310), today's most upvoted paper, stops self-distillation collapsing by controlling output entropy. [Strong Starts](https://arxiv.org/abs/2611.34397) finds a plain weight-average of specialist models already matches 200 steps of distillation. The shared lesson: pick the teacher and the starting point first, then tune the loss.
