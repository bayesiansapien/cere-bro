# Two limits on self-improving agents

[Source](https://arxiv.org/abs/2612.14010) · [Second paper](https://arxiv.org/abs/2612.15488) · [Source note](https://academy.dair.ai/papers/improving-the-improver-does-recursive-harness-improvement-emerge-in-web-search-a-2612.14010) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** Better harness editors do not keep getting better, and one tuned agent usually beats a team on compute. One paper tracks every generation of an agent that rewrites a search agent's harness. The other measures how many agents to use when agents keep improving code.

<div class="dg-title">Gains saturate in two directions</div>
<div class="dg-sub">More generations and more agents both stop paying.</div>

```mermaid
flowchart LR
C["Creator agent<br/><small>edits the harness</small>"] --> E["Executor agent<br/><small>does the search</small>"]
  E --> J["Judge one round<br/><small>misses slow side effects</small>"]
  J --> C
  A["Agent swarm<br/><small>parallel attempts</small>"] --> I["Rare new ideas<br/><small>only source after saturation</small>"]
  class C,E core
  class J err
  class A input
  class I loop
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Purple is the agent pair, red is the weak point, blue is the swarm, amber is what still drives progress.</div>

## Key points

- Evolved creators can beat the original, but gains rise and fall instead of adding up.
- Executors do improve: recall on BrowseComp-Plus goes from 82.3% to over 92% with fewer searches.
- In-context learning rises then saturates. Speedup and efficiency follow a power law in agent count.
- One agent with a tuned exploration setting is usually the most compute-efficient.

## Mechanism

A generation-by-generation protocol (CMU), and a theory plus experiments that split progress into in-context learning, idea diversity and parallel speedup (Meta Superintelligence Labs).

## Relation to prior pages

- Agrees with the Meta program-search study (12-06): no evolutionary system clearly beat a greedy loop at equal cost.

## Gaps

Web search and code hill-climbing only, with simple harness loops.

## Related

[self-evolving-agents](self-evolving-agents.md) · [multi-agent-systems](multi-agent-systems.md)
