# Harness reality check: livelock, single vs multi-agent, unchecked state

**TL;DR.** Compaction can loop agents forever; one tuned agent matches multi-agent designs; agents do not verify their own state.

<div class="dg-title">Compaction loop and guard</div>
<div class="dg-sub">Progress means new output.</div>

```mermaid
flowchart LR
  R["Read"] --> C["Compact"]
  C --> L["File lost"]
  L --> R
  R --> M["Monitor"]
  M --> X["Stop"]
  class R input
  class C,M loop
  class L err
  class X exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- Livelock (2612.29384): 60/62 predictions; six released harnesses reproduced; 132M input tokens in one Hermes run; monitor stopped 48/48 loops, 0/48 controls.
- SAS vs MAS (2612.28759): on Sonnet 5 and Gemini 3.8 Flash, SAS match or beat MAS, up to 3x cheaper; MAS wins only on weaker backbones.
- Remembering (2612.11030): compaction ends missed actions, not wrong values; agents follow silently edited records.

## Relation to prior wiki

Updates [agent harness engineering](agent-harness-engineering.md) and [agent memory](agent-memory.md). Tension with the Capy Swarms vendor report on multi-agent gains.

## Source

[2612.29384](https://arxiv.org/abs/2612.29384), [2612.28759](https://arxiv.org/abs/2612.28759), [2612.11030](https://arxiv.org/abs/2612.11030). Raw: `raw/twitter/feed/`, `raw/huggingface/`.
