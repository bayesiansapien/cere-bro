# Meta's Ads Serving Efficiency Agent: finding savings is easy, proving them is not

**Date:** 2026-12-08
**Links:** [Post](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)

## TL;DR

"Agents find efficiencies faster than we can prove them safe." An agent that coordinates other agents to tune the servers running Meta's ad ranking models. Good settings differ by model and chip, and go stale as traffic changes. Cautious defaults leave capacity idle across the fleet.

<div class="dg-title">Agents draft, engineers decide, canaries confirm</div>
<div class="dg-sub">No agent can change production on its own.</div>

```mermaid
flowchart LR
  D["Shared data<br/><small>latency, routing, load tests</small>"] --> O["Top agent<br/><small>ranks deployments by impact</small>"]
  K["Domain skills<br/><small>rules and exclusions</small>"] --> O
  O --> S["Subagents<br/><small>draft config changes</small>"]
  S --> E["Engineer<br/><small>approves each change</small>"]
  E --> C["Canary rollout<br/><small>monitored, reversible</small>"]
  C -->|lessons| K
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class D,K input
  class O,S core
  class E loop
  class C exit
  linkStyle 5 stroke:#f08c00,stroke-width:2px
```

<div class="dg-legend">Blue is knowledge, purple an agent, amber the human gate and feedback, green the rollout.</div>

**What's the core novelty?**
Engineers' judgement is written down as "skills", including when not to act. Example: low compute use does not justify shrinking a service that is actually limited by memory bandwidth. The agents cover autoscaling, load balancing, traffic routing, container sizing and retiring unused services.

**Key takeaways**
- In four months it contributed about two-thirds of the service's capacity efficiency target.
- One team launched a model with twice the compute per request on about the same hardware footprint.
- Every proposal is reviewed by an engineer and rolled out through a canary (a small monitored trial).
- Meta names validation, not discovery, as the bottleneck now.

**Gaps in the study**
No baseline for how much engineers would have found without it. No rate of rejected or rolled-back proposals, and no token cost.

**Industrial implication**
Expect "serving efficiency agents" at other large operators. The scarce asset is a trustworthy automated check, which is where tooling money should go.

## Relation to prior wiki

- Operational counterpart to [Inference Routing](2026-12-07-inference-routing-systems-survey.md) (12-07, routing decides serving cost).
- Concept pages: [LLM routing](llm-routing.md), [agent harness engineering](../agentic-systems/agent-harness-engineering.md).

## Raw source

- [2026-12-08-000335-labs.md](../../raw/labs/2026-12-08-000335-labs.md)
