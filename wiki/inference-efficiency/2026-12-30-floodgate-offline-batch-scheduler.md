# Floodgate: a scheduler for offline LLM batch jobs

**Source:** Kurate cs.AI weekly top 20 · [Paper](https://arxiv.org/abs/2612.43420) · [Raw](../../raw/kurate/2026-12-31-cs-ai.md)

**TL;DR:** Offline batch jobs (data generation, evaluation, distillation) run on engines tuned for chat. Ordering long outputs first and capping KV memory before it overflows finishes a batch 17.8% faster than vLLM's default.

<div class="dg-title">Stop admitting before the cache overflows</div>
<div class="dg-sub">The whole workload is known up front, so the scheduler can plan.</div>

```mermaid
flowchart LR
  Q["Batch requests<br/><small>all known up front</small>"] --> O["Order<br/><small>long outputs first</small>"]
  O --> G["Admission gate<br/><small>caps KV footprint</small>"]
  G --> E["vLLM engine<br/><small>prefill mixed with decode</small>"]
  E --> R["Faster batch<br/><small>17.8% less time</small>"]
  E -->|overflow| P["Preemption<br/><small>recompute evicted KV</small>"]
  class Q input
  class O,G loop
  class E core
  class R exit
  class P err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the batch, amber is scheduling, purple is the engine, green is the gain, red is wasted recomputation.</div>

**Findings**
- Reactive preemption wastes up to 20.8% of scheduled work recomputing evicted KV.
- On Llama-3.1-8B, one A100, ShareGPT: 17.8% faster end to end and 83% less KV recomputation than reordering alone.
- Across three models and three datasets: up to 19.6% faster, 11.4% on average.
- Removing all preemption is the slowest setting. Some is worth paying.

**Limits:** single GPU, offline only, and decode length must be predicted.

**Relation to prior wiki pages:** The KV cache page has treated eviction as a serving-latency problem. This prices it for throughput jobs, including the distillation runs covered in [LiveOPD](2026-12-30-liveopd-advantage-freshness.md).
