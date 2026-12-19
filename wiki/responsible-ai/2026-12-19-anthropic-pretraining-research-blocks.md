# Anthropic: safeguards on AI research

**TL;DR.** From the next Opus, LLM pretraining research is blocked with visible fallback, and training changes slow improvement at AI R&D.

<div class="dg-title">Two controls, one visible</div>
<div class="dg-sub">Blocks act per request; training limits are built in.</div>

```mermaid
flowchart LR
  Q["Research request"] --> B["Block check<br/><small>pretraining topics</small>"]
  B -->|hit| F["Older Claude<br/><small>visible fallback</small>"]
  B -->|pass| M["New model<br/><small>trained to know less</small>"]
  class Q input
  class B loop
  class F err
  class M core
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- Blocked: pretraining data, tokenizers, architectures, optimizers, scaling, at all sizes.
- Not blocked on next Opus: most RL and kernel work; more blocks may follow.
- Training changes limit pretraining, architecture and kernel skill; honesty and general coding reported within noise.
- Internal research models are not limited. Next major pretraining run delayed at least six weeks.

## Relation to prior wiki

Updates [responsible AI](responsible-ai.md). Bears directly on the efficiency topics this wiki tracks as compute multipliers.

## Source

[Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research). Raw: `raw/labs/2026-12-19-103514-labs.md`.
