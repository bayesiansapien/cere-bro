# Skill Lock-In and PAWL: retiring harmful skills in self-evolving libraries

**TL;DR:** Agents that save their own skills can keep harmful ones, because sparse use and lenient judges hide the harm. PAWL randomly withholds skills to build a matched no-skill baseline.

<div class="dg-title">Withhold a skill sometimes, or you never learn it hurts</div>
<div class="dg-sub">The missing no-skill comparison is what lets bad advice survive.</div>

```mermaid
flowchart LR
  T["Task<br/><small>new request</small>"] --> G["Coin flip<br/><small>skill on or off</small>"]
  G --> W["With skill<br/><small>outcome scored</small>"]
  G --> N["Without skill<br/><small>matched baseline</small>"]
  W --> C["Confidence bound<br/><small>safe to re-check</small>"]
  N --> C
  C --> R["Keep or retire<br/><small>based on real effect</small>"]
  class T input
  class G,C loop
  class W,N core
  class R exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the control logic, purple is the two arms, green is the decision.</div>

## Key findings

- Retires 16 of 18 planted harmful skills against 2 for a success-count baseline, in one optimistic-feedback setting.
- Admits 15 of 18 helpful coding skills and 0 of 18 harmful ones.
- Normalizing success counts by use is not enough.

## Gaps

Harmful skills are planted, and the judges are simulated in part.

## Relation to prior work

Adds the missing removal test to the skill-library line.

Concept page: [self-evolving-agents](self-evolving-agents.md)

Source: [link](https://arxiv.org/abs/2612.38463). Raw: `raw/twitter/feed/`
