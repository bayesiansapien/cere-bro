---
title: "The Economics of LLM-Driven Program Search: what model, method and budget achieve"
date: 2026-12-06
source: https://arxiv.org/abs/2612.04951
raw: ../../raw/twitter/feed/2026-12-06-morning-ranked.json
tags: [program-search, evolutionary-search, cost, agent-budget, alphaevolve]
---

# The Economics of LLM-Driven Program Search (Meta)

**TL;DR.** AlphaEvolve-style search has an LLM propose code changes, a scorer rate them, and the best programs seed the next round. Teams must split a budget across the model, the search method and the number of attempts, and earlier work varied one at a time with different cost units. This paper runs 20 tasks in six domains, seven search methods (three open evolutionary systems, four simple controls) and nine models from three families, all scored in one environment. Half the tasks are too saturated to rank methods. On the rest: (1) the cost unit decides which method leads. Per attempt an evolutionary system ranks first for Codex and Qwen, but these use up to 4.3x the median net tokens, and at equal cost none clearly beats Greedy or Parallel Greedy Search. (2) A stronger model buys more than a better search method for Claude and Qwen, about equal for Codex. With Claude the strongest model beat the weakest 95% of the time, versus 82% for the best method over plain sampling. (3) Budget has diminishing returns: Sonnet going from 1,000 to 3,000 attempts tripled cost with no clear gain.

<div class="dg-title">Pay for the model first, a greedy loop second, budget last</div>
<div class="dg-sub">SFPG hands each chain from a strong model to a cheaper one.</div>

```mermaid
flowchart LR
  B["Budget<br/><small>tokens, equal cost unit</small>"] --> M["Strong model<br/><small>starts each chain</small>"]
  M --> G["Greedy loop<br/><small>build on best program</small>"]
  G -->|handoff| C["Cheaper model<br/><small>continues the chain</small>"]
  C --> Q["Best program<br/><small>scored in one harness</small>"]
  G -.->|past 1,000 attempts| W["Wasted spend<br/><small>3x cost, no clear gain</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class B input
  class M,C core
  class G loop
  class Q exit
  class W err
```

<div class="dg-legend">Blue is budget, purple models, amber the search loop, green the result, red wasted spend.</div>

## Proposal and numbers
Strong-First Parallel Greedy Search (SFPG): a strong model starts each chain, then a computationally cheaper model takes over. On held-out tasks it matches Parallel Greedy Search and the open systems at 0.16 to 0.70 times their cost in token-rate units.

## Relation to the wiki
- A routing result in disguise: model strength front-loaded, cheap model later, exactly the strong-then-cheap pattern of [Intervention-to-Skill](../ai-routing/2026-12-05-intervention-to-skill.md) style cascades.
- Agrees with [HarnessTax](2026-12-05-harnesstax.md) (12-05): the scaffolding around a model moves the bill more than it moves the result.
- Gap: three model families, 20 tasks, half saturated. Tasks where search machinery matters more may sit in the unsaturated half.
