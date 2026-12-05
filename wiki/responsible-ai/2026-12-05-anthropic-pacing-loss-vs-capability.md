---
title: "Anthropic shows its loss curve to argue about pacing"
date: 2026-12-05
source: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
tags: [pacing, compute-thresholds, evaluation, anthropic]
---

# Anthropic shows its loss curve to argue about pacing

**TL;DR.** Jared Kaplan responds to OpenAI's proposal to pace the frontier with pretraining-loss limits. Anthropic publishes its loss curve and internal capability index, argues loss misses reinforcement learning gains, can be gamed and would push labs toward RL, and says most Claude models released this year used under 1e26 training FLOPs.

<div class="dg-title">Pretraining loss cannot see most of what changed</div>
<div class="dg-sub">Reinforcement learning moves capability while the loss number sits still.</div>

```mermaid
flowchart LR
  P["Pretraining<br/><small>lowers loss</small>"] --> M["Base model<br/><small>loss measurable early</small>"]
  M --> R["RL stage<br/><small>teaches skills</small>"]
  R --> C["Capability index<br/><small>jumps a lot</small>"]
  M --> L["Loss limit<br/><small>blind to RL</small>"]
  L -->|pushes labs| R
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class P input
  class M,R core
  class C exit
  class L err
  linkStyle 4 stroke:#e03131,stroke-width:2px
```

<div class="dg-legend">Blue is the first stage, purple is the model, green is measured capability, red is the proposed limit and its side effect.</div>

> Anthropic says most Claude models it released this year were trained with less than 1e26 FLOPs (total training calculations).

**What is it about?**
Co-founder Jared Kaplan answers OpenAI's proposal that labs cap progress using pretraining loss (how poorly a raw model predicts text).

**What problem does it solve?**
Pacing needs a shared number. Labs rarely publish any.

**What's the core novelty?**
Anthropic publishes its own loss curve beside its version of the Epoch Capabilities Index (many benchmarks combined into one score).

**Key takeaways**
- GPT-4o and o1 sat at about the same loss while the index went from 127 to 142.5.
- Loss would have blocked GPT-4.5 before the more capable o3.
- Loss can be gamed, and a loss cap would push work into reinforcement learning.
- The lowest-loss model on Anthropic's plot is an internal one, its most capable deployed internally.

**Gaps in the study**
Each lab measures loss on its own codebase, so curves cannot be compared. The captured text ends before the final recommendations.

**Industrial implication**
The compute disclosure matters for policy. Rules keyed to 1e26 FLOPs training runs may miss models at the frontier.

## Relation to prior wiki pages

- Continues the pacing essays ingested 12-03.
- Weakens compute-threshold style regulation. The captured text ends before the final recommendations.

**Links:** [Post](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) · [The Information](https://www.theinformation.com/briefings/anthropic-reveals-key-metrics-answer-openai-pacing-proposal)
**Concepts:** [responsible-ai](responsible-ai.md)
**Raw source:** `raw/labs/2026-12-05-113550-labs.md`
