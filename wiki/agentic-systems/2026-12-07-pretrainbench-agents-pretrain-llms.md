# PreTrainBench: agents pretrain language models from scratch

**Sources:** [PreTrainBench](https://pretrainbench.org/) · [Gemini 4 Neon seed 2 paper](https://pretrainbench.org/papers/1123-192759-70e0/) (via X feed)

**TL;DR.** Agents get 16 H100s for 24 hours to pretrain a model. Gemini 4 Neon leads the few-shot score (35.6 ± 0.8); GPT-6.2 Astra has the best test bits-per-byte (0.7125). Three runs per agent.

<div class="dg-title">The agent owns the whole pretraining run</div>
<div class="dg-sub">Only the final score is measured from outside.</div>

```mermaid
flowchart LR
  B["Budget<br/><small>16 H100s, 24 hours</small>"] --> A["Agent<br/><small>code, data, ablations</small>"]
  A --> R["Training runs<br/><small>search then final model</small>"]
  R --> P["Self-written paper<br/><small>agent reports results</small>"]
  R --> S["Private test<br/><small>bits per byte, few-shot</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class B input
  class A,R core
  class P loop
  class S exit
```

<div class="dg-legend">Blue is the budget, purple the agent and its runs, green the outside score, amber the self-report.</div>

## Key claims
- Leaderboard few-shot: Neon 35.6, GPT-6.2 Astra 34.7, Claude Opus 5.5 31.8, Kimi K3.1 Pro 30.4.
- One Neon run: 5.38B-parameter MoE (32 experts, top-4), 1.06B active, 25 training runs.
- That run's paper and page header disagree (53.87% core average versus 36.3; about 35B versus 37.0B tokens). Metrics also differ across its sections.

## How it relates to prior wiki pages
- A larger, outside-scored version of the agent-does-ML-research thread. See [agent training environments](agent-training-environments.md) and [self-evolving agents](self-evolving-agents.md).

## Gaps
Small sample, maintainers not named on the page read, score gaps close to run-to-run noise.
