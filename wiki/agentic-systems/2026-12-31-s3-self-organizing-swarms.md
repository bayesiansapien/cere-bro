# s3: agents learn when to talk, with no assigned roles

**TL;DR:** Reinforcement learning on a shared team reward beat copying successful swarms and rewarding agents one by one, on two small tasks.

**Source:** arXiv (a November paper, surfaced on X this window)  
**Links:** [Paper](https://arxiv.org/abs/2611.08615)

<div class="dg-title">One team score, free choice to talk</div>
<div class="dg-sub">Nobody assigns planner or critic.</div>

```mermaid
flowchart LR
  T["Task<br/><small>split information</small>"] --> A["Copies of one model<br/><small>work at own pace</small>"]
  A -->|send or read| M["Messages<br/><small>optional sharing</small>"]
  M --> A
  A --> R["Team reward<br/><small>success minus tokens</small>"]
  R -->|train| A
  R --> O["Emergent roles<br/><small>less repeated work</small>"]
  A -->|bigger teams| X["Gains fade<br/><small>solo level at 16</small>"]
  class T input
  class A core
  class M,R loop
  class O exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the task, purple is the agents, amber is messaging and reward, green is the gain, red is the limit.</div>

## What it is
A training method where several copies of a small model decide how long to work alone and when to share.

## Problem
Most multi-agent systems use fixed hand-written roles that do not adapt to the task.

## Core novelty
All agents get one team reward, discounted by tokens used. Advantage (how much better a try was) is computed across team attempts, not per agent.

## Key takeaways
- With four agents, success on a pooled-information task is 93%, against 35% for copying good swarms and 13% for individual rewards.
- Turning messages off cuts exploration success by 19 points.
- Teams trained at four and run at eight solve over 25x more coordination problems than the best baseline.

## Gaps
Two tasks, models of 0.6B and 1.7B, one training run per condition. At 16 agents success matched training solo.

## Implication
Team behavior may become a trained property rather than a framework config. It is far from coding swarms today.

## Relation to prior wiki pages
Pairs with the 12-30 agent teams page, where Salesforce found agents check each other in under 9% of tasks. s3 trains that behavior instead of prompting it.

**Raw source:** `raw/twitter/feed/2026-12-31-morning.json (local capture, not published)`
