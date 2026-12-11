# How predictable is expert routing in MoE models?

[Source](https://arxiv.org/abs/2612.13265) · [Raw](../../raw/huggingface/2026-12-10-how-predictable-is-expert-routing-in-moe-models.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** About 90% of next-token routing is fixed by the past, but only 18% at 64 tokens ahead. A mixture-of-experts model picks a few specialist sub-networks for each token. This measures how early that pick can be known, across sixteen models.

<div class="dg-title">The past decides the near future, not the far one</div>
<div class="dg-sub">Forking a decoding state into eight branches separates weak predictors from truly open routes.</div>

```mermaid
flowchart LR
H["Past states<br/><small>layers and steps</small>"] --> P["Predictor<br/><small>guesses next experts</small>"]
  P --> F["Prefetch<br/><small>load from slow memory</small>"]
  F --> D["Decode<br/><small>saves modeled time</small>"]
  S["Unsampled tokens<br/><small>not yet known</small>"] -.-> X["Open routes<br/><small>cannot be predicted</small>"]
  class H input
  class P core
  class F loop
  class D exit
  class S,X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is known history, purple is the predictor, amber is the loading step, green is the gain, red is what nobody can know yet.</div>

## Key points

- Median ceiling about 90% for the next token, falling to about 18% at 64 steps.
- The best predictor captures about half of the next-token ceiling, and more data or capacity does not raise it.
- Prefetching saves 12% to 14% of modeled decode time for one user over a slow link. Batched expert loading gains little.
- The same experts recur 7x more than chance one step later and 3.9x at 64 steps.

## Mechanism

Split routing variance by forking one state into sampled branches, which gives a ceiling and the share a real predictor captures.

## Relation to prior pages

- Practitioner counterpart: the 12-10 hot-expert caching report on a 12GB RTX 3060, and today's LookAtMyQuant and Basalt releases that keep busy experts resident.
- Millie 2 and KEEP (12-04) already used routing as a memory placement signal.

## Gaps

Decode time is modeled, not measured on hardware, and the link case is the friendliest one.

## Related

[kv-cache](kv-cache.md)
