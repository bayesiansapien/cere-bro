---
title: "Simulate, Render, Measure: a video agent that measures its own physics"
date: 2026-12-04
source: HuggingFace Daily Papers + Kurate cs.AI #13 (2612.03471)
tags: [agents, verification, video-generation, harness, cost]
---

# PhysVideo: check the delivered output, not the plan

**TL;DR.** Video generators draw a convincing bouncing ball whose motion ignores the prompt. PhysVideo simulates the motion, has a generator render it, then measures acceleration, period and rebound ratio in the delivered video and compares them with the simulation. A wrong program is repaired by re-simulating (no generator cost); a drifted render costs one more generator call. On a sealed split of 300 rigid-body tasks it passes 86.3% (55.7% under a stricter verified check), against 1.6% for text-to-video with a vision-language judge picking the best of eight samples, using 1.3 to 2.7 generator calls instead of eight.

<div class="dg-title">Measuring the output beats sampling it eight times</div>
<div class="dg-sub">The two repair paths have very different prices.</div>

```mermaid
flowchart LR
  P["Prompt<br/><small>requested physics</small>"] --> S["Simulate<br/><small>write motion program</small>"]
  S --> R["Render<br/><small>video generator</small>"]
  R --> M["Measure<br/><small>track real motion</small>"]
  M -->|program wrong| S
  M -->|render drifted| R
  M -->|agrees| O["Video + bill<br/><small>requested, simulated, measured</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class P input
  class S,R core
  class M loop
  class O exit
  linkStyle 3 stroke:#f08c00,stroke-width:2px
  linkStyle 5 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is the request, purple is generation, amber is measurement and retry, green is the delivered result.</div>

## Key points
- Beats an agent that checks only the simulation by 11.6 to 17.9 points on single-event tasks, across five planners, under an independent measurer.
- Measurable outcomes pick better renders than learned judges and train a better open planner than a judge's filter.

## Gaps
- Rigid-body physics only. The stricter verified pass rate is 30 points below the headline.

## Relation to prior wiki
- **Confirms** the verifier-first thread: [Green CI](2026-12-04-agent-shorts-handoffs-green-ci-memory.md), [research agents](2026-12-04-research-agents-fantasticml-scientist-world.md).
- Concept page: [agent-harness-engineering](agent-harness-engineering.md).

**Source:** [arXiv 2612.03471](https://arxiv.org/abs/2612.03471) · raw: `raw/huggingface/2026-12-03-simulate-render-measure-a-video-generation-agent-that-measur.md`
