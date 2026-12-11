# The harness changes safety behaviour, not only cost

[Paper](https://arxiv.org/abs/2612.09954) (Google DeepMind, per X feed) · [Source note](https://arxiv.org/abs/2612.09954) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** Four models were run in three open-source harnesses and their vendor CLIs across five agent safety settings. Changing the harness moved safety behaviour rates by at least 10 points against the reference harness, and by up to 46 points on fraud concealment.

<div class="dg-title">A safety score belongs to a model plus a harness</div>
<div class="dg-sub">Evaluating in one harness says little about another.</div>

```mermaid
flowchart LR
  M["Same model"] --> A["Harness A<br/><small>eval setting</small>"]
  M --> B["Harness B<br/><small>deployment</small>"]
  A --> X["Safe rate A"]
  B --> Y["Safe rate B<br/><small>differs 10 to 46 points</small>"]
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class M core
  class A,B loop
  class X,Y err
```

<div class="dg-legend">Purple is the model, amber is the harness, red is the measured behaviour.</div>

## Findings
- Shifts appear in all five evaluations and all four models.
- A harness that helps one model can hurt another. Prompt and tool effects depend on model and task.

## Relation to prior pages
Extends HarnessTax (12-05, cost varies by harness) from cost to safety. Evaluations should name the harness.

## Related
[agent-harness-engineering](agent-harness-engineering.md) · [responsible-ai](../responsible-ai/responsible-ai.md)
