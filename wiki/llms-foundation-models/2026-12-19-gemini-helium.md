# Gemini Helium (model card)

**TL;DR.** A cheaper Gemini adapted from Hydrogen that outscores it on many card benchmarks, with frontier-safety thresholds not ruled out.

<div class="dg-title">Cheaper tier, higher score</div>
<div class="dg-sub">A routing input.</div>

```mermaid
flowchart LR
  H["Hydrogen"] --> A["Adapt"]
  A --> He["Helium<br/><small>fewer output tokens</small>"]
  He --> U["Parallel subagents"]
  He --> S["Safety flags<br/><small>bio, cyber</small>"]
  class H input
  class A core
  class He,U exit
  class S err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- AA Index v5.1: 55 (Hydrogen 50, Sonnet 5.5 52, GPT-6.1 Terra 47).
- Terminal-Bench 4.1 60.0% (Sonnet 5.5 63.9%); GraphWalks 86.8% (Hydrogen 58.5%); HLE-Diamond 64.7%.
- 1M context, March 2026 cutoff.
- Bio and cyber CCLs cannot be ruled out; stealth TCL rule-out not made.
- Arena: $1.25 vs $1.51 per task against Hydrogen.

## Relation to prior wiki

Extends the reasoning-effort and cost-per-task line on [LLM routing](../ai-routing/llm-routing.md).

## Source

[Model card](https://deepmind.google/models/model-cards/gemini-helium/). Raw: `raw/labs/2026-12-19-103514-labs.md`.
