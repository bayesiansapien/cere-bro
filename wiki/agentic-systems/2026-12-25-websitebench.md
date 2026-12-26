# WebsiteBench: can agents rebuild websites by exploring them?

**TL;DR:** Agents get 16 hours to explore a live site in a browser and rebuild it without source code. They copy pages far better than working features.

<div class="dg-title">Pages get copied, workflows do not</div>
<div class="dg-sub">Hidden tests check multi-step actions and state after a restart.</div>

```mermaid
flowchart LR
  S["Live site<br/><small>browser access only</small>"] --> A["Agent<br/><small>16 hours to build</small>"]
  A --> R["Replica<br/><small>offline copy</small>"]
  R --> P["Page tests<br/><small>71.2 percent pass</small>"]
  R --> W["Workflow tests<br/><small>21.8 percent pass</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class S input
  class A,R core
  class P exit
  class W err
```

<div class="dg-legend">Blue is the source, purple is the agent and its build, green is what works, red is what fails.</div>

## Key findings

- 70 sites, 46,916 hidden tests, eight frontier models: pass rates from 7.3% to 26.1%.
- Claude Opus 5.5 is best: 71.2% on page responses, 21.8% on interactive workflows.
- Agents fail to reproduce 89.7% of the stateful workflows they explored.
- Three failure modes: underexploring, not implementing what they saw, and stopping early.

## Gaps

Read from the abstract only.

## Relation to prior work

Concept page: [agent-benchmarks](agent-benchmarks.md)

Source: [arXiv](https://arxiv.org/abs/2612.39766). Raw: `raw/huggingface/2026-12-24-websitebench-can-ai-agents-rebuild-websites-through-browser.md`
