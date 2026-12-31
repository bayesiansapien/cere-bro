# SingGuard-RSI-4B: a safety check that costs one forward pass

**TL;DR:** The guard never writes out reasoning. It reads the probability of one token, so a check takes about 182 ms.

**Source:** Ant Group / inclusionAI model release (lab release feed)  
**Links:** [Model card](https://huggingface.co/inclusionAI/SingGuard-RSI-4B)

<div class="dg-title">Put the history first, the rule last</div>
<div class="dg-sub">Many rules then reuse one cached prefix.</div>

```mermaid
flowchart LR
  S["Agent history<br/><small>messages and tool calls</small>"] --> K["Cached prefix<br/><small>shared across checks</small>"]
  P["Policy text<br/><small>rule in plain words</small>"] --> M["4B guard<br/><small>one forward pass</small>"]
  K --> M
  M --> A["A or B score<br/><small>violation probability</small>"]
  A -->|allow| G["Run tool<br/><small>action proceeds</small>"]
  A -->|block| X["Stop call<br/><small>before it executes</small>"]
  class S,P input
  class K loop
  class M core
  class G exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the reused cache, purple is the guard, green is allowed, red is blocked.</div>

## What it is
An open (Apache-2.0) safety model for agents and chat, built on Qwen3.5-4B. You write the rule in plain language and it scores whether an action breaks it.

## Problem
Guards that reason step by step are too slow to sit in front of every tool call.

## Core novelty
It asks a yes or no question and reads the score of a single token. The prompt puts the long history before the rule, so vLLM and SGLang (popular serving engines) can reuse the cached history across rules.

## Key takeaways
- Median 181.96 ms per check on one GPU, 19 to 39x faster than three reasoning guards.
- 79.68% accuracy across seven agent safety benchmarks, ahead of all ten baselines on the card.
- 97.18% composite compliance when rules change at run time, with no retraining.

## Gaps
All numbers are from the model card. Trained context is 8,192 tokens and verified only to 24,576, short for long agent runs.

## Implication
Guardrails are becoming cheap enough to run on every action. Prompt order is now a cost decision.

## Relation to prior wiki pages
Same prefix layout logic as the Frames page (12-21, cache writes dominated spend). The efficiency angle is rare in safety releases.

**Raw source:** [2026-12-31-103719-labs.md](../../raw/labs/2026-12-31-103719-labs.md)
