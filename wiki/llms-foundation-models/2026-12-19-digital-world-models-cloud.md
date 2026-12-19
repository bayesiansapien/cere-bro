# Digital World Models for cloud infrastructure (2612.26213)

**TL;DR.** Small world models forecast infrastructure behaviour better than large time-series models. Cross-source confirmed (HF + Kurate).

<div class="dg-title">Forecast and simulate</div>
<div class="dg-sub">Two small models.</div>

```mermaid
flowchart LR
  T["Telemetry"] --> A["cloud-l<br/><small>predict</small>"]
  T --> G["cloud-g<br/><small>simulate</small>"]
  class T input
  class A,G core
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- 1.3M and 8.0M parameters beat 29 forecasters in 50+ configs, including models up to 2.5B.
- First study on scenario workloads, unseen environments.

## Relation to prior wiki

A small-specialist counterexample relevant to [scaling laws](scaling-laws.md).

## Source

[arXiv 2612.26213](https://arxiv.org/abs/2612.26213). Raw: `raw/huggingface/2026-12-17-*`, `raw/kurate/2026-12-19-cs-ai.md`.
