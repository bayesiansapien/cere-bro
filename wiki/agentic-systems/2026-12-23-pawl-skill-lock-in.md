# Skill lock-in and PAWL

**Date:** 2026-12-23 · **Source:** [arXiv 2612.38463](https://arxiv.org/abs/2612.38463) (surfaced on X) · **Raw:** `raw/twitter/feed`

**TL;DR.** Self-evolving agents keep harmful skills when the skill is rarely used and the judge is lenient. PAWL randomly withholds skills to build matched controls and removes them on statistically valid bounds.

<div class="dg-title">Hide a skill sometimes to learn what it is worth</div>
<div class="dg-sub">A matched no-skill run beats a lenient judge's success count.</div>

```mermaid
flowchart LR
  T["Matched task<br/><small>skill would apply</small>"] --> R["Random withhold<br/><small>coin flip</small>"]
  R --> W["With skill<br/><small>outcome</small>"]
  R --> N["Without skill<br/><small>outcome</small>"]
  W --> D["Retire or keep<br/><small>anytime-valid bounds</small>"]
  N --> D
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class T input
  class R loop
  class W core
  class N core
  class D exit
```

<div class="dg-legend">Blue is the task, amber is the random gate, purple is the two arms, green is the decision.</div>

## Key claims

- Retires 16 of 18 planted harmful skills, against 2 for the success-count baseline.
- Admits 15 of 18 helpful coding skills and none of 18 harmful ones.
- Gap: the optimistic feedback is simulated.

## Relation to prior work

A measurement fix for the skill libraries on the [harness engineering page](agent-harness-engineering.md).

## Links

[Agent harness engineering](agent-harness-engineering.md)
