# Anthropic raises two risk ratings and delays pretraining

[Source](https://www.anthropic.com/news/risk-report-updates) · [Raw](../../raw/labs/2026-12-11-171443-labs.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** Misalignment risk is still "low" but higher than in August, and automated AI research risk moves from "low" to "uncertain". Two updates to Anthropic's August Risk Report, covering internal models.

<div class="dg-title">A stronger model, weaker confidence, slower schedule</div>
<div class="dg-sub">The change comes from capability and security, not from an observed incident.</div>

```mermaid
flowchart LR
M["Model 7<br/><small>much more capable</small>"] --> C["Less confidence<br/><small>harder to assess</small>"]
  C --> R["Ratings raised<br/><small>alignment and AI R and D</small>"]
  W["Weight security<br/><small>not yet strong enough</small>"] --> R
  R --> D["Pretraining delayed<br/><small>until January</small>"]
  R --> S["New controls<br/><small>restricted clusters, gates</small>"]
  class M input
  class C,W err
  class R loop
  class D,S exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the new model, red is the open problem, amber is the rating change, green is the response.</div>

## Key points

- Some models now deliver improvements end to end that go directly into production, though AI research is not fully automated.
- Anthropic says no frontier developer has security strong enough against the best-resourced attackers.
- A 14-day wait before using new models for capability research is being tried.
- Risk assessments now precede RL training and internal deployment, with officer approval.

## Mechanism

A written link from risk ratings to schedule: the next pretraining run is delayed to January pending better weight security and alignment.

## Relation to prior pages

- Follows Anthropic's pretraining-misalignment study (12-10).
- The same day Anthropic published research suggesting AI may now be doubling its rate of capability progress.

## Gaps

The posts rely partly on subjective judgment, and the underlying measurements are in separate documents not captured here.

## Related

[responsible-ai](responsible-ai.md)
