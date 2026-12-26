# The Harness: code first, learned policy second, language model last

**TL;DR:** One harness turns a foundation model into a policy for robots, desktops and games. Each decision is tried by code, then by a learned policy, then by the language model.

<div class="dg-title">The language model is the last resort, not the first</div>
<div class="dg-sub">Cheap code answers most steps. The model only writes and revises the code.</div>

```mermaid
flowchart LR
  O["Observation<br/><small>screen or camera</small>"] --> C["Code and guards<br/><small>react in 0.001 s</small>"]
  C -->|not enough| S["Learned policy<br/><small>bounded skill</small>"]
  S -->|not enough| M["Language model<br/><small>2.25 s per reply</small>"]
  M -->|writes code| C
  C --> K["Fixed shield<br/><small>checks every command</small>"]
  K --> A["Action<br/><small>robot or desktop</small>"]
  class O input
  class C loop
  class S core
  class M err
  class K loop
  class A exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is code, purple is a trained policy, red is the slow costly model, green is the action.</div>

## Key findings

- 59.4% on OSWorld, 13 points above the underlying GUI policy.
- 72.12 score (64.58% success) on 34 RoboDojo tasks.
- Reflex tree responds in 0.001 s median against 2.25 s for a model reply.
- One Minecraft run beat the Ender Dragon on an unseen seed.

## Gaps

The Minecraft result is a single run. Token cost per task is not in the abstract.

## Relation to prior work

Third cost-moves-into-the-harness result this week after [INTELLECT-4](2026-12-23-intellect-4-harness-cotraining.md).

Concept page: [agent-harness-engineering](agent-harness-engineering.md)

Source: [link](https://arxiv.org/abs/2612.39739). Raw: `raw/twitter/feed/`
