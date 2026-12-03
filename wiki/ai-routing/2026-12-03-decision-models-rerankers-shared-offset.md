---
title: "Decision models as rerankers, the Shared Offset audit, and Instinct-Reranker"
date: 2026-12-03
source: https://arxiv.org/abs/2611.35121
raw: ../../raw/huggingface/
tags: [decision-models, reranking, routing, cost, fine-tuning]
---

# Decision models as rerankers, and what their fine-tunes actually learn

**TL;DR.** Three papers on the same day treat decision models (small models that answer yes/no, pick an option or score, with a probability per answer, and write no text) as a mature, cheap retrieval and gating layer, and one of them asks what their fine-tunes really are.

1. **Decision Models as Rerankers (2611.35121).** 22 setups built on 19 decision models from 12 vendors, against 9 dedicated rerankers, on 35 test sets from four benchmarks. The best (Perplexity Decider v1.2/v1.3) match the best commercial rerankers (nDCG@10 0.540, same as Voyage Rerank 3 and Cohere Rerank 4 Pro) at **20-45% of their cost**. Decision models lead on reasoning-heavy queries (17 of 22 setups beat the best dedicated reranker); dedicated rerankers still lead BEIR by 0.02. Practical gotchas: in multiple-choice mode some models lose accuracy when candidates arrive shuffled, so keep first-stage order; and the top model on the Artificial Analysis Decision Index (13 Nov) is the *weakest* reranker of 14 indexed models in multiple-choice mode.
2. **One Offset, Many Models (2611.39674).** An "Offset Split" replaces each fine-tune's weight update with its mean effect, a constant that cannot depend on the prompt. Across 31 releases from 26 groups on Qwen3.5-4B/2B and Gemma-4-E4B, the offset alone gives +4.5 to +10.7 Decision Index points in 20 of 22 releases that gain 8-25. Offsets from different groups point the same way and are swappable; their average added to an untouched base gains **+8.8 to +10.5 points with no training**, versus +1.2 for a fitted label-logit bias. What the best releases add beyond that is input-dependent.
3. **Instinct-Reranker (2612.00868, 0.8B/2B/4B, open).** One model that both ranks well and makes stable threshold decisions (keep/drop, "is anything relevant"), trained so its P(yes) level stays stable across retrains.

<div class="dg-title">One cheap forward pass now does the reranker's job</div>
<div class="dg-sub">The decision model scores each passage; no text is generated, so cost tracks input tokens only.</div>

```mermaid
flowchart LR
  Q["Query + top-k<br/><small>first-stage search order</small>"] --> D["Decision model<br/><small>P(yes) per passage</small>"]
  D -->|keep order| R["Reranked list<br/><small>nDCG@10 0.540</small>"]
  D -->|threshold| G["Keep/drop gate<br/><small>is anything relevant?</small>"]
  R --> A["Agent context<br/><small>20-45% of API cost</small>"]
  G --> A
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class Q input
  class D core
  class R,G loop
  class A exit
```

<div class="dg-legend">Blue is input, purple is the decision model, amber is the two uses (ranking and gating), green is what the agent receives.</div>

## Relation to prior wiki pages
- **Confirms the 10-28 per-option vs joint finding** ([small decision models as routers](2026-10-28-small-decision-models-as-routers.md)): reading options jointly is cheaper but order-sensitive (12-23% flips on reorder). Today's "keep first-stage order" warning is the same failure seen from the reranking side.
- **Second leaderboard warning in two months:** after SO-Arena (11-14, the best accuracy model ranked only seventh on reliability, [summary](2026-11-14-decision-models-reliability-depth-roles.md)), the Decision Index leader is now the worst multiple-choice reranker. Category leaderboards do not transfer to roles.
- **One Offset fits the 11-14 adaptive-computation result** that decision information lives in intermediate layers and the last six layers can be dropped: most of a decision fine-tune is a shared, input-independent shift, which is closer to calibration than to new skill. Same cautionary direction as the 12-02 weight-editing audits ([summary](../agentic-systems/2026-12-02-maco-rl-wsp-audits-opd-thinking-switches.md)): a large headline gain turns out to be a simple switch.
- **Same-day practitioner signal:** Ramp's CTO lists Jev's decision API next to MCP and agent skills as an abstraction that raised productivity as much as a smarter model (Pragmatic Engineer podcast), and Subquadratic ships "SubQ Snap", a long-context decision model, next to Savant.
- Concept page: [llm-routing](llm-routing.md).

**Research angle.** If most of a decision fine-tune is a shared offset, can a router be built as "base model + Shared Offset + tiny input-dependent adapter", and does the offset transfer across base families or only within one?

Sources: [2611.35121](https://arxiv.org/abs/2611.35121) · [2611.39674](https://arxiv.org/abs/2611.39674) · [2612.00868](https://arxiv.org/abs/2612.00868) · raw: [rerankers](../../raw/huggingface/2026-12-02-decision-models-as-rerankers-matching-commercial-rerank-apis.md), [offset](../../raw/huggingface/2026-12-02-one-offset-many-models-a-weight-space-audit-of-decision-mode.md), [instinct](../../raw/huggingface/2026-12-02-instinct-reranker-from-ranking-to-decisions-in-retrieval.md)
