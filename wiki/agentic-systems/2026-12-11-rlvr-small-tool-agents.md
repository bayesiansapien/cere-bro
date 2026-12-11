# When the loop closes: reward training for small tool agents

[Paper](https://arxiv.org/abs/2612.11854) · [Source note](https://arxiv.org/abs/2612.11854) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** Seven variants of single-turn RLVR (reinforcement learning with automatically checked rewards) gave no gain over the supervised start. Running the tool loop during training took a 2B agent from 4.3% to 58.7% completed trajectories, level with a 4B agent.

<div class="dg-title">The reward cannot see failures that need two turns</div>
<div class="dg-sub">Redundant reload loops only appear when tools actually run.</div>

```mermaid
flowchart LR
  S["Single-turn RL"] --> F["Loop failures<br/><small>invisible to reward</small>"]
  L["Closed-loop RL<br/><small>tools executed</small>"] --> G["58.7% completed"]
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class S,L loop
  class F err
  class G exit
```

<div class="dg-legend">Amber is the training setup, red is the blind spot, green is the result.</div>

## Related
[rl-for-llms](../llms-foundation-models/rl-for-llms.md) · [tool-calling](tool-calling.md)
