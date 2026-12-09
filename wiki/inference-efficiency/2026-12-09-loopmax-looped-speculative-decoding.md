---
title: "LoopMax: speculative decoding built for looped transformers (9.9x)"
date: 2026-12-09
topic: inference-efficiency
source: HuggingFace Daily Papers (63 upvotes, 12-08), arXiv 2612.11533
raw: ../../raw/huggingface/2026-12-08-loopmax-aggressive-speculative-decoding-for-looped-transform.md
---

# LoopMax: speculative decoding built for looped transformers

**TL;DR.** A looped transformer reuses the same block of layers several times to get depth from few weights, which makes each decoded token slow. LoopMax drafts several tokens at once using the target model's own weights and its final-loop KV cache at shallow depth, then verifies across loop depths so one full-depth pass can check several drafted blocks. Across three looped models and seven benchmarks the authors report 9.9x faster decoding on average, 1.9x the speedup of DFlash and 2.8x that of LoopSpec, with mean acceptance length above 16 tokens. Abstract only: no alphaxiv overview exists yet, and we have not read the full text.

<div class="dg-title">The drafter is the model itself, run shallow</div>
<div class="dg-sub">No separate draft network to train; the cache from the last loop is the draft's context.</div>

```mermaid
flowchart LR
  P["Prefix<br/><small>tokens so far</small>"] --> D["Shallow drafter<br/><small>same weights, fewer loops</small>"]
  KV["Final-loop KV<br/><small>cache from the target</small>"] --> D
  D --> B["Draft blocks<br/><small>several tokens each</small>"]
  B --> V["Full-depth check<br/><small>verifies many blocks at once</small>"]
  V -->|accept| O["Output tokens<br/><small>over 16 per step</small>"]
  V -->|reject| D
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class P,KV input
  class D,B core
  class V loop
  class O exit
```

<div class="dg-legend">Blue is input, purple is drafting, amber is the verify-or-redraft decision, green is accepted output.</div>

## Relation to prior wiki pages
- **Extends [looped transformers](../llms-foundation-models/looped-transformers.md).** The page tracks looping as a way to buy depth without parameters. The recurring objection is decode latency. LoopMax is the first paper in the wiki aimed squarely at that cost.
- **Same family as [Final-Loop Mixtures (12-08)](../llms-foundation-models/2026-12-08-final-loop-mixtures.md)**, which branches the last loop instead of looping deeper, and [MoLT (11-27)](../llms-foundation-models/2026-11-27-mixture-of-loops-molt-dylomo.md), which shares a KV cache across loops. Three papers in two weeks now treat the final-loop cache as the thing to reuse.
- **Confirms [speculative decoding](speculative-decoding.md)** as the default answer to a slow decoder. The wiki's rule so far: the drafter's cost and the acceptance length decide the win. Mean acceptance above 16 is unusually high.

**Research angle.** Looped models are rare in production. A 9.9x gain on a model class few people serve limits near-term impact. The test that matters: does the method hold on a looped MoE at scale, where draft and verify have to agree on routing?
