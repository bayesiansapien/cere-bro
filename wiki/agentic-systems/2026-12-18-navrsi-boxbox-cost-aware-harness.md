# NavRSI and BOXBOX: self-improving harnesses that count cost

**TL;DR.** Two papers, one day, same direction: harness self-improvement is being scored on cost and time, not just success. NavRSI ([arXiv 2612.25663](https://arxiv.org/abs/2612.25663), DAIR-highlighted on X) optimizes task success, safety, token use and tool-call cost together. BOXBOX ([arXiv 2611.09218](https://huggingface.co/papers/2611.09218), HF 28 upvotes) lets an agent revise its own harness mid-task with hot reloading, on a new long-running benchmark called PerfRace. Raw: `raw/huggingface/2026-12-17-boxbox-recursive-harness-self-improvement-for-long-running-p.md`, `raw/twitter/feed/`.

<div class="dg-title">Harness search now has a cost axis</div>
<div class="dg-sub">NavRSI always works on the weakest of four objectives.</div>

```mermaid
flowchart LR
  P["Pareto frontier<br/><small>harnesses on 4 objectives</small>"] --> W["Pick weakest<br/><small>or an unexplored trade-off</small>"]
  W --> E["Edit hooks<br/><small>guided by skill base</small>"]
  E --> T["Run benchmark<br/><small>success, safety, tokens, calls</small>"]
  T --> P
  S["NavSkill<br/><small>edits that helped or hurt</small>"] --> E
  T --> S
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class P exit
  class W loop
  class E,T core
  class S input
```

<div class="dg-legend">Green is the kept set, amber is the choice step, purple is the work, blue is memory of past edits.</div>

## Results

- NavRSI on SWE-bench Verified (Gemini-4-Argon): matches Meta-Harness resolve rate with 43% fewer tokens and 26% fewer tool calls. Best overall score on all five backbones on Terminal-Bench 2.0 and three of five on SWE-bench, up to 63% and 138% above the base harness. Found harnesses transfer across benchmarks.
- BOXBOX on PerfRace: Speedup@4h of 1.70x against 1.54x for the strongest baseline (Frozen Harness, offline Harness Evolution, Harness Scaling) under matched budgets.

## Relation to the wiki

Confirms the cost-aware turn in [agent-harness-engineering](agent-harness-engineering.md): earlier pages such as [harnesstax](2026-12-05-harnesstax.md) and [harness cost and agent token traffic](2026-12-13-harness-cost-and-agent-token-traffic.md) argued cost belongs in the objective. BOXBOX extends the earlier [BOXBOX/Shepherd runtime](2026-11-10-boxbox-shepherd-harness-runtime.md) note to online revision.

## Research angle

Gap: both report on coding tasks. Do cost-aware Pareto harnesses survive tasks where tokens buy real accuracy, and does mid-task self-revision risk the regressions the [gated self-improving harness](2026-11-19-gated-self-improving-harnesses.md) work warned about?
