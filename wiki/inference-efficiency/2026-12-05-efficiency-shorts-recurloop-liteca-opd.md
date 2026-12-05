---
title: "Efficiency shorts: Recurloop, LiteCa, Sol3, FLUNG, KL-free OPD, commitment tuning"
date: 2026-12-05
source: HuggingFace Daily Papers, Google Research, Meta Engineering, X feed
tags: [architecture, caching, distillation, post-training, diffusion]
---

# Efficiency shorts (2026-12-05)

**TL;DR.** Several items cut compute or memory without more parameters: shared-weight looping (Recurloop), low-rank feature caches (LiteCa), sparse video attention (Sol3), parallel language flow models (FLUNG), a KL-free distillation signal, and a one-stage reasoning post-training loss.

<div class="dg-title">Reuse the same weights in two directions</div>
<div class="dg-sub">Recurloop loops across depth and across tokens while keeping a clean token path.</div>

```mermaid
flowchart LR
  T["Token<br/><small>clean pathway</small>"] --> L["Shared layers<br/><small>looped in depth</small>"]
  H["Carried state<br/><small>previous token's end</small>"] --> L
  L --> N["Next token<br/><small>receives history</small>"]
  N -->|feedback| H
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  class T input
  class L core
  class H,N loop
  linkStyle 3 stroke:#f08c00,stroke-width:2px
```

<div class="dg-legend">Blue is the token, purple is shared compute, amber is the carried loop.</div>

- **Recurloop** ([2612.03907](https://arxiv.org/abs/2612.03907)): 113M-1.3B, up to 2.39x FLOP efficiency, 1.64-1.85x H100 training speedup, parallel KV caching keeps 87-93% of single-pass decode speed. Small scale only.
- **LiteCa** ([2612.06318](https://arxiv.org/abs/2612.06318)): low-rank AdaLN structure cuts diffusion feature-cache memory 90-99%.
- **Sol3** ([2611.32562](https://arxiv.org/abs/2611.32562)): 86% attention sparsity, 3.07x attention speedup on video diffusion.
- **FLUNG 8B** ([2612.06003](https://arxiv.org/abs/2612.06003)): language flow model, distillable to 13x speedup.
- **KL-free on-policy distillation** ([2609.33791](https://arxiv.org/abs/2609.33791), resurfacing): +1/-1 reward is comparable to KL (65.1 vs 64.1 on one Qwen3-4B math pair, 17.9 vs 18.2 on a Llama pair). Extends [the 10-01 page](2026-10-01-opd-scaling-laws-saki-kl-free.md).
- **Commitment tuning** ([Google](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/)): a Tsallis q-log loss family from RLVR (q=0) to marginal likelihood (q=1). Cold-start GRPO scored zero; high q escaped.
- **Meta Long Memory Search** ([post](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/)): retrieval over ads history, 5-10x better modeling ROI than linear history scaling.

**Concepts:** [knowledge-distillation](knowledge-distillation.md) · [kv-cache](kv-cache.md)
**Raw sources:** `raw/huggingface/2026-12-04-*`, `raw/labs/2026-12-04-230205-labs.md`
