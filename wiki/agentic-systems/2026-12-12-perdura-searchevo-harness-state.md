# Perdura and SearchEvo: where the harness keeps state, and how it evolves

**TL;DR.** Two HuggingFace papers on 12-11 argue about the division of labor inside an agent harness (the loop that builds context and runs actions). Perdura says the model decides and the runtime keeps task state, so the model sees a projection of it, not a transcript. SearchEvo says the harness itself can be improved at test time if you lock the evaluation layers and evolve only four causally ordered execution layers. Sources: [Perdura](https://huggingface.co/papers/2612.05288) (2612.05288), [SearchEvo](https://huggingface.co/papers/2612.15230) (2612.15230). Raw: `raw/huggingface/2026-12-11-perdura-*.md`, `raw/huggingface/2026-12-11-rethinking-search-agents-*.md`.

<div class="dg-title">The runtime owns the state, the model owns the decision</div>
<div class="dg-sub">Perdura replaces the growing transcript with a live program state the model reads a view of.</div>

```mermaid
flowchart LR
  M["Model<br/><small>decides next action</small>"] -->|code action| R["Runtime<br/><small>executes, keeps state</small>"]
  R --> S["Program state<br/><small>variables, files, results</small>"]
  S -->|projection| M
  R -.->|killed mid-task| X["Resume<br/><small>from stored state</small>"]
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class M core
  class R loop
  class S input
  class X exit
```

<div class="dg-legend">Purple is the model, amber is the runtime loop, blue is state, green is recovery.</div>

## Numbers
- **Perdura:** on the score-cost Pareto frontier in 7 of 8 model-benchmark settings against four widely used harnesses. Without the state mechanisms a strong model holds its score at 11 to 38% higher cost.
- **SearchEvo:** beats six external harnesses across model scales, up to +10.1 DRACO points, up to 6.9x fewer tool calls, on frozen DeepSeek-V4.1-Flash, Qwen3.8-27B and Qwen3.5-9B backbones.

## Relation to the wiki
- Same direction as Freehand (12-03, a stripped-down harness with a roughly 200-word prompt beat first-party harnesses) and Anthropic's harness anti-patterns post (12-08): less scaffolding, but Perdura moves state out of the prompt rather than deleting structure.
- SearchEvo is a gated self-improving harness in the lineage of [agent harness engineering](agent-harness-engineering.md); its locked evaluation layers answer the "judge noise" objection raised in earlier harness-evolution pages.
- Gap: neither reports behavior when the runtime state itself is wrong or poisoned.
