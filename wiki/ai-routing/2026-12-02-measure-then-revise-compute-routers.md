---
title: "Measure Then Revise: harness self-improvement finds compute routers, then breaks the token budget"
date: 2026-12-02
source: https://arxiv.org/abs/2611.39968
raw: ../../raw/huggingface/2026-12-01-measure-then-revise-budgeted-compute-routers-from-a-harness.md
tags: [llm-routing, test-time-compute, harness-engineering, self-improvement]
signal: "HuggingFace 12-01; industry same window: Google Antigravity Orchestrator (mid-task model switching), Ramp Router (public), NVIDIA NeMo Switchyard in ServiceNow"
---

# Measure Then Revise: budgeted compute routers

**TL;DR.** The paper audits automated harness self-improvement (a proposer model rewrites the prompts and code around a frozen executor) across 75 full-loop runs, 966 harnesses and over 445,000 tau-bench conversations, on unseen tasks and with a 2x output-token budget. Prompt guidelines and execution guards barely transfer (-3.0 to +0.2 points). What does transfer is **Python compute routers**: code that decides how much reasoning effort each step gets. 95.6% (172/180) beat their starting harness across five proposer models. But 60.6% (109/180) blow the token budget. **Measure-then-revise** measures token use at each reasoning level and revises an expensive router instead of discarding it. Budget violations fall from 38/72 to 2/72, wasted search episodes fall 53%, and all six revised GLM-5.3 seeds gain on held-out tasks (11.6 ± 2.9 points versus 5.4 ± 6.4 for discard-and-resample). Automated evolution reaches roughly uniform-medium-effort performance without weight training.

<div class="dg-title">The loop's best invention is a router, and it overspends</div>
<div class="dg-sub">Measuring token cost per effort level turns budget-breaking routers into keepers.</div>

```mermaid
flowchart LR
  P["Proposer model<br/><small>rewrites the harness</small>"] --> H["Candidate harness<br/><small>prompts, guards, code</small>"]
  H --> R["Compute router<br/><small>effort per step</small>"]
  R --> M["Measure tokens<br/><small>per effort level</small>"]
  M -->|over budget| RV["Revise router<br/><small>keep, not discard</small>"]
  RV --> R
  M -->|within budget| O["Held-out gain<br/><small>+11.6 points</small>"]
  H -.->|prompts only| N["No transfer<br/><small>-3.0 to +0.2</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class P input
  class H core
  class R,M,RV loop
  class O exit
  class N err
  linkStyle 4 stroke:#f08c00,stroke-width:2px
  linkStyle 5 stroke:#f08c00,stroke-width:2px
  linkStyle 6 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Amber is the routing loop, green the kept result, red the edits that never transferred.</div>

## Key findings
- Routing is the only harness edit type that generalizes; prose guidance does not.
- Most discovered routers are budget-blind. Measuring cost per effort level is cheap and rescues them.
- Under search-only selection, revise beats resample on both mean gain and variance.
- Compared with uniform-effort baselines and three reimplemented compute allocators, evolved routers land near uniform medium effort. So the loop rediscovers effort allocation rather than surpassing hand-built allocators.

## Industry in the same window
- **Google Antigravity Orchestrator** switches between Gemini 4 Carbon and Hydrogen mid-task and explicitly contrasts itself with static first-turn routers: near-Carbon Terminal-Bench 4.0 success, 19% faster, 24% less quota.
- **Ramp Router** (router.com) went public: a fallback router that became a cost router (cheapest provider-model-tier expected to meet the deadline, per-route failure and latency stats). Ramp says it cut its own AI bill 30%.
- **NVIDIA NeMo Switchyard** routes ServiceNow queries to small models and escalates to large ones.

## Relation to prior wiki
- Continues the 11-26 shift that "routing moved from a gateway in front of the task into the harness inside the trajectory" (Delegent, advisor mode, effort escalation). This paper shows an automated loop *discovers* that layout on its own.
- Confirms the self-improvement measurement problem: Feedback-free self-evolution (11-24) and the agents-manufacture-significance result (11-21) said loops pick bad edits without a reliable grader. Here the grader exists, but cost is the unmeasured axis. Revising on measured cost is the fix.

See [llm-routing](llm-routing.md), [test-time-compute-allocation](../inference-efficiency/test-time-compute-allocation.md), [agent-harness-engineering](../agentic-systems/agent-harness-engineering.md).
