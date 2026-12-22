# Agentic inference needs a shared storage tier for KV state

**TL;DR:** IBM Research argues that agent sessions wait on tools and humans most of the time, yet their KV cache (the saved attention state) must be kept. That state can outgrow the combined GPU memory (HBM) and CPU memory of a fleet. Adding GPU servers to hold it buys accelerators to solve a memory problem. A shared external storage tier should be a first-class part of inference platform design.

<div class="dg-title">Idle sessions should leave the GPU, not the system</div>
<div class="dg-sub">State is parked on shared storage, so any engine can resume it.</div>

```mermaid
flowchart LR
  A["Agent turn<br/><small>long prefix, short decode</small>"] --> H["GPU memory<br/><small>hot, scarce, expensive</small>"]
  H -->|idle| S["Shared storage tier<br/><small>cheap, large, durable</small>"]
  S -->|resume| H
  S --> E["Any engine<br/><small>survives worker failure</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class A input
  class H err
  class S core
  class E exit
```

<div class="dg-legend">Blue is the workload, red is the scarce resource, purple is the proposed tier, green is the payoff.</div>

## Key findings
- Workload shape: about 90% prefix match across turns, prefill-to-decode ratios of 70:1 to 200:1, 50 to 100 turns, 200K to 2M tokens of context per trajectory.
- A first-order capacity model bounds useful storage performance from below (a floor) and above (an Amdahl-limited ceiling). Storage capacity scales far more cheaply than GPU-attached memory when active compute demand is low relative to total session state.
- Why shared rather than a drive per node: any engine can reach the state, capacity and bandwidth scale without buying accelerators, state survives worker failure, and one tier can serve many clusters.

## How it relates to the wiki
- Same pressure from the host side: [Agent Concurrency Beyond Paging](https://arxiv.org/abs/2612.27996) measured Claude Code sessions busy only 4.7% of wall-clock time and kept an estimated 75 to 84% of session memory out of RAM by hibernating idle ones.
- Extends the [KV cache](kv-cache.md) tiering thread and the [memory hierarchy](../hardware/memory-hierarchy.md) page: the new tier sits below DRAM.

**Research angle:** the model is first-order. Open question: restore latency from storage versus recompute for 1M-token prefixes, which decides where the crossover sits.

Source: [arXiv 2612.29155](https://arxiv.org/abs/2612.29155) (DAIR pick, Dec 17) · raw: `raw/dair/2026-12-21-180253-dair-academy.md`
