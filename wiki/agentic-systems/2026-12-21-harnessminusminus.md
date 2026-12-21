# HarnessMinusMinus: stop paying the model to say "run the tests"

**TL;DR:** Agents call the model after every tool result, even when the next step was already decided. A harness is the code around a model that decides what it sees and which tools run. This one lets the model write several next actions at once, each with a condition.

<div class="dg-title">The model plans several steps, plain code runs them</div>
<div class="dg-sub">The model is called again only when a check fails or a new decision is needed.</div>

```mermaid
flowchart LR
  M["Model<br/><small>writes next actions</small>"] --> G["Decision graph<br/><small>actions plus conditions</small>"]
  G --> C["Guard check<br/><small>safe to run?</small>"]
  C -->|pass| T["Run tool<br/><small>no model call</small>"]
  T -->|next node| C
  C -->|fail| M
  T --> O["Task done<br/><small>fewer tokens</small>"]
  class M core
  class G input
  class C loop
  class T,O exit
  linkStyle 4 stroke:#e03131,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Purple is the paid model, blue is the plan, amber is the check, green runs without the model, red is the fallback.</div>

## Source
[Paper](https://arxiv.org/abs/2610.32813) · Microsoft Research Asia and Tsinghua, arXiv 2610.32813 (resurfaced via X)
Raw capture: `raw/twitter/feed/2026-12-20-evening-210004-ranked.json` (local)

## Problem
Every extra model call re-reads the whole history. Many of those calls decide nothing new.

## Approach
The plan is stored as a graph of actions, dependencies and checks. Plain code runs a step when its check passes. A genuinely new decision goes back to the model. Training feedback then refines the graph-building rules, with weights frozen.

## Findings
- On HumanEval (a coding test), Codex keeps 90.82% success while tokens per task fall from 66.72k to 47.02k.
- DeepSeek Harness goes from 71.43% to 85.71% success while tokens fall from 96.28k to 11.62k.
- On the MBPP coding set, reusing graphs cuts cost 26.91% against single-use graphs.

## Limits
Mostly small coding benchmarks with short tasks. Open-ended work has fewer steps that can be checked in advance.

## Why it matters
This is token savings with no retraining. Expect harness makers to batch predictable tool calls, which also cuts cache reads and writes.

## Relation to prior pages
Complements Recurva (a two-layer self-improving harness, gains only where an online checker exists). Both improve the harness with frozen weights. See [agent harness engineering](agent-harness-engineering.md).
