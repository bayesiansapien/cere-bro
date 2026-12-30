# LiveOPD: keep the old cache, refresh the baseline

**Source:** HuggingFace Daily Papers · [Paper](https://arxiv.org/abs/2612.42984) · [Raw](../../raw/huggingface/2026-12-29-liveopd-advantage-freshness-governs-stability-in-asynchronou.md)

**TL;DR:** Asynchronous distillation went unstable because of one stale number, not because of the stale cache. On-policy distillation (the student writes its own answers and a teacher scores every token) is faster when generation and training run at different times. The price is that answers come from slightly old weights.

<div class="dg-title">The stale cache was never the problem</div>
<div class="dg-sub">Only the student's probability inside the advantage must be current.</div>

```mermaid
flowchart LR
  W["Rollout workers<br/><small>old weights, keep KV</small>"] --> B["Batch<br/><small>token and teacher score</small>"]
  B --> T["Trainer<br/><small>current weights</small>"]
  T --> Q["Live baseline<br/><small>current student probability</small>"]
  Q --> U["Stable update<br/><small>matches synchronous</small>"]
  T -->|stale baseline| X["Oscillation<br/><small>truncation bloat</small>"]
  T -->|new weights| W
  class B input
  class W,T core
  class Q loop
  class U exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is data, purple is the two model roles, amber is the fix, green is stable training, red is the failure.</div>

**What is it about?**
On-policy distillation (the student writes its own answers and a teacher scores every token) is faster when generation and training run at different times. The price is that answers come from slightly old weights.

**What problem does it solve?**
Teams rebuild the rollout KV cache after each weight update to keep training stable. That costs most of the speed gained.

**What's the core novelty?**
The authors split the training gradient. A stale student probability pushes the student away from its own samples. Using the live probability cancels that push, so the cache can be kept.

**Key takeaways**
- Rebuilding caches gives no reliable gain and does not stop the failure.
- Keeping caches with a live baseline matches synchronous training and runs 2.19 to 2.25x faster on math and about 6x faster on 64K-context agents.
- It needs one teacher number per token and recovers 67 to 89% of the math gap to the teacher, but only 20 to 24% on agents.

**Gaps in the study**
Several controls use one random seed. Some agent and interpolation cells are not run. The theory assumes exact ratios that the real pipeline clips.

**Industrial implication**
This is a near-free recipe for distillation pipelines on long agent runs. Check which baseline your trainer uses before paying for cache rebuilds.

**Relation to prior wiki pages**
Confirms the direction of the 12-25 node-ratio paper (train-to-rollout GPU ratio sets staleness) with a second lever. Also pairs with the DAIR pick from Qwen (12-24) showing that supervising 1% of tokens, chosen by gradient size, matches full on-policy distillation.
