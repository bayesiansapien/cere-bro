# Asynchronous RL Done Right: balance the nodes before bounding staleness

**TL;DR:** Disaggregated asynchronous RL puts training and rollout on separate GPU nodes. The paper shows the train-to-rollout node ratio, not only the staleness cap, sets step time and staleness.

<div class="dg-title">Set the node split first, then the staleness cap</div>
<div class="dg-sub">Staleness comes from how fast rollouts arrive compared with how fast the trainer eats them.</div>

```mermaid
flowchart LR
  R["Rollout nodes<br/><small>generate trajectories</small>"] --> B["Buffer<br/><small>waits for trainer</small>"]
  B --> T["Train nodes<br/><small>update the weights</small>"]
  T -->|new weights| R
  N["Node ratio<br/><small>train to rollout split</small>"] --> R
  T --> O["Trainer too slow<br/><small>rollouts queue, go stale</small>"]
  class R,T core
  class B input
  class N loop
  class O err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Purple is GPU pools, blue is the queue, amber is the setting to tune, red is the failure.</div>

## Key findings

- 59 reasoning RL runs: balancing the ratio gives 1.80 to 2.15x update throughput and 1.47 to 2.24x faster time to target AIME accuracy.
- All eight collapses happened under train-bound allocations above staleness 15.
- Train-rollout log-probability mismatch flagged all eight collapses before reward fell.
- Relaxing the staleness cap adds no throughput once rollouts stop limiting.

## Gaps

Models are Qwen3-4B and Qwen3-30B-A3B. Larger clusters are untested.

## Relation to prior work

Pairs with [online draft co-training](2026-09-09-online-draft-co-training-speculative-rl.md), which speeds the rollout side of the same loop.

Concept page: [rl-for-llms](../llms-foundation-models/rl-for-llms.md)

Source: [link](https://arxiv.org/abs/2612.39594). Raw: `raw/huggingface/2026-12-24-asynchronous-rl-done-right-balance-the-nodes-before-bounding.md`
