---
title: "LoopTitan and TALA: parameter revisit buys almost nothing at matched budgets, but loops can share one KV base"
date: 2026-12-02
source: https://arxiv.org/abs/2611.34821
source2: https://arxiv.org/abs/2611.39694
raw: ../../raw/huggingface/2026-12-01-looptitan-what-does-parameter-revisit-buy-a-mixture-of-exper.md
tags: [looped-transformers, moe, kv-cache, scaling, optimizers]
signal: HuggingFace 12-01 (LoopTitan #4 of the day, 99 upvotes); Kurate cs.LG #8 adjacent (looped MoE under matched budgets, 2611.34276); also MoTA (2611.39477) and MoLo (2611.41582) the same day
---

# LoopTitan and TALA

**TL;DR.** LoopTitan runs the control experiment the looped-transformer wave had been missing. It takes the strongest looped mixture-of-experts recipe and builds matched non-looped controls (same parameters, FLOPs and KV budget). The control keeps all of the gain. Most of it comes from **network shape** (more layers, fewer experts per layer) and the rest from a **residual scale**, which the authors prove acts as a lower learning rate on revisited layers. That helps under AdamW and disappears under Muon. With extra compute at fixed parameters, one extra loop beats doubling the experts, but a deeper standard MoE at equal parameters and compute recovers **90.2%** of that gain under Muon. The team releases 17 models, a pre-registered experiment log, and LoopTitan-Base as a stronger MoE baseline. TALA (Token-Anchored Latent Attention), from a different group the same day, attacks the other loop tax: the KV cache grows linearly with recursion depth. TALA shares one per-token base latent across all layers and loops and adds small stage latents, for about **12x KV compression**, **28.4% fewer training FLOPs** and **1.92x training compute efficiency** at matched NLL versus a vanilla looped model.

<div class="dg-title">The loop's gain was mostly shape and optimizer, not reuse</div>
<div class="dg-sub">LoopTitan peels the looped recipe apart; revisit is the last factor and it adds almost nothing.</div>

```mermaid
flowchart LR
  R["Looped MoE recipe<br/><small>state of the art</small>"] --> S["Network shape<br/><small>deeper, fewer experts</small>"]
  R --> RS["Residual scale<br/><small>acts as lower LR</small>"]
  R --> V["Parameter revisit<br/><small>the loop itself</small>"]
  S -->|most gain| G["Matched control<br/><small>keeps all gain</small>"]
  RS -->|AdamW only| G
  V -->|near zero| X["Revisit effect<br/><small>vanishes under Muon</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class R input
  class S,RS,V core
  class G exit
  class X err
  linkStyle 3 stroke:#2f9e44,stroke-width:2px
  linkStyle 5 stroke:#e03131,stroke-width:2px
```

<div class="dg-legend">Blue is the recipe, purple its parts, green where the gain lives, red the part that adds nothing.</div>

## Key findings

**LoopTitan (2611.34821)**
- Matched-budget decomposition: a non-revisit control retains all of the looped recipe's gain. Shape explains most of it, residual scale the rest.
- Residual scale is equivalent to a lower learning rate on revisited layers. It helps because AdamW gives uneven per-layer step sizes; Muon keeps them near equal, so the benefit vanishes.
- Beyond matched budgets (more compute, same parameters), one extra visit gains more than doubling the experts. A deeper non-looped MoE at equal parameters and compute gets 90.2% of that under Muon.
- LoopTitan-Base (no revisit, no residual scale) matches the strongest looped recipe under Muon. 17 pretrained models released; experiment record public as GitHub issues with pre-registered predictions. "Phase 1" report.

**TALA (2611.39694)**
- Learned memory-sharing policies show early KV representations are broadly reusable across recursions, intermediate ones less so. So split KV into a shared base plus compact stage-specific latents.
- One base latent per token, derived from the token's initial representation, shared across all physical layers and recursions. Each layer decodes base plus current stage into K and V.
- ~12x KV compression, 28.4% fewer training FLOPs, lower validation NLL, higher commonsense and RULER-NIAH scores than vanilla looped Transformers at equal tokens. IsoFLOP fits show no predicted crossover against three baselines. Gains grow under aggressive compression and carry over to non-looped Transformers.

**Same-day loop papers**
- **MoTA** (2611.39477): uses the same attention weights to both read and write a compact target for the next loop, via soft moment matching with a closed-form step size; consistent pretraining gains over standard looped Transformers at four sizes.
- **MoLo** (2611.41582): unties loop depth per modality. A 188M-trainable model beats 13 of 15 text-to-image generators on five prompt-following benchmarks with under 3% of their parameters; the generated modality improves with loops, the conditioning modality needs at most one.

## Relation to prior wiki

- **Resolves (negatively) the 11-28 Looking Ahead bullet** that asked for a compute-matched looped scaling study: "If gains vanish under matched compute, it was a parameter-efficiency story, not a compute one." LoopTitan says exactly that for parameter revisit, at least under Muon. It does not undercut loops as a **parameter** saver (Inkling 2 Mini, 11-21; SenseNova-Loop-9B, 11-24) or as a convert-don't-pretrain path (LoopRes 11-25, MoLT retrofit 11-27). It undercuts claims that the loop itself is a better use of compute than depth.
- **Contradiction to track:** MoLT (11-27) reported 1.7x token efficiency over OLMo3 at 700M, and SMELT/LoopCoder-v2 said two loops are optimal at matched budgets. Neither ran LoopTitan's shape-matched, optimizer-matched control. Whether MoLT's KV-as-interface gain survives that control is now the open question.
- **KV thread:** TALA is the strongest answer yet to the per-loop KV traffic LoopCache (11-22) named as the hidden cost. It goes further than GLM-5.4's 128-token window for extra passes (11-24) and MoLT's position-restricted KV (11-27): there is one cache base per token, period.

See [looped-transformers](looped-transformers.md), [kv-cache](../inference-efficiency/kv-cache.md), [scaling-laws](scaling-laws.md).
