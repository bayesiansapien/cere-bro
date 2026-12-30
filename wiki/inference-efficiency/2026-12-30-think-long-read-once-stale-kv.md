# Think Long, Read Once: the input cache goes stale

**Source:** HuggingFace Daily Papers · [Paper](https://arxiv.org/abs/2612.46915) · [Raw](../../raw/huggingface/2026-12-30-think-long-read-once-reasoning-models-still-pay-for-the-size.md)

**TL;DR:** A reasoning model reads the prompt once, then thinks for thousands of tokens using notes it took before it knew what mattered. The paper studies multi-step questions over long inputs. The input KV cache is frozen after the first read, while the model's reasoning keeps discovering new names it needs to look up.

<div class="dg-title">Re-read only the rows the model mentions</div>
<div class="dg-sub">Refreshing 0.23% of the cache repairs most lookup errors.</div>

```mermaid
flowchart LR
  P["Prompt<br/><small>many candidate facts</small>"] --> K["Frozen KV<br/><small>written before question links</small>"]
  K --> T["Reasoning chain<br/><small>thinks step by step</small>"]
  T -->|names a bridge| F["Refresh rows<br/><small>keys and values, all layers</small>"]
  F --> K
  K -->|stale| W["Wrong lookup<br/><small>distractors crowd it out</small>"]
  F --> A["Right lookup<br/><small>most errors repaired</small>"]
  class P input
  class K,F loop
  class T core
  class A exit
  class W err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the cache and its repair, purple is reasoning, green is fixed, red is the failure.</div>

**What is it about?**
The paper studies multi-step questions over long inputs. The input KV cache is frozen after the first read, while the model's reasoning keeps discovering new names it needs to look up.

**What problem does it solve?**
More facts in the prompt means worse answers, and longer thinking does not fix it. The cause was assumed to be length or position.

**What's the core novelty?**
With length and position held fixed, the damage comes from the number of competing facts. Their combined weight drowns the right one. Updating the cached keys and values of only the mentioned rows, at every layer, restores the lookup without growing the cache.

**Key takeaways**
- Accuracy on multi-step lookups drops 10.4 to 24.0 points as candidate facts are added, across four reasoning models.
- Refreshing 0.23% of rows repairs 86.6% of misreads. Overwriting in place without replaying later tokens repairs only 3.1%.
- A simple sharpening of attention cannot work once a wrong fact is already ahead.

**Gaps in the study**
Causal tests use dense 8B to 32B models from two families. The repair is an external wrapper, not built into decoding, and its delay and replay cost cap the benefit. On free text it fixes only part of the errors.

**Industrial implication**
Cache reuse has a quality cost that hit-rate dashboards do not show. Expect selective refresh to become a serving feature for long document tasks.

**Relation to prior wiki pages**
Gives a mechanism for a question the KV cache page has tracked as cost only. ReSink (12-25, hybrid-attention sinks) and StrideKV (12-23, retrieves cache on a fixed schedule) both treat cached entries as fixed once written.
