# CalibFlow and DESA: training-free merging gets budget-aware

**Date:** 2026-12-25 · **Source:** [arXiv 2612.38977](https://arxiv.org/abs/2612.38977), [arXiv 2612.39741](https://arxiv.org/abs/2612.39741) · **Raw:** `raw/huggingface/2026-12-25-calibflow-self-calibrated-spectral-flow-for-training-free-mo.md`

**TL;DR.** Two merging methods stop averaging weights blindly. CalibFlow uses prompt activations to find where each specialist's change matters. DESA rebalances how much update energy each RL-trained expert keeps.

<div class="dg-title">Merging picks where each specialist's change still matters</div>
<div class="dg-sub">No gradient training. The inputs tell the merge which weight directions to protect.</div>

```mermaid
flowchart LR
  S["Specialists<br/><small>same base model</small>"] --> A["Activations<br/><small>where changes matter</small>"]
  A --> F["Spectral flow<br/><small>one combined update</small>"]
  F --> M["Merged model<br/><small>same size as base</small>"]
  S -->|naive averaging| X["Overlap<br/><small>experts interfere</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class S input
  class A loop
  class F core
  class M exit
  class X err
```

<div class="dg-legend">Blue is input, amber is measurement, purple is the merge, green is the result, red is the failure.</div>

## Key claims

- CalibFlow: four base models, two architecture families, 4 to 16 experts, beats baselines with no per-task tuning.
- DESA: RL-with-verifiable-rewards updates look sparse at low precision and differ a lot in size, which misleads SFT-era methods.
- Neither abstract states headline numbers.
- The Uni-Merge-Qwen3.5-0.8B DomainMix model card reports Common-8 46.36 to 55.19 and names ModuleFit, a different method, so that number is not CalibFlow's.

## Relation to prior work

[Merge Once, Then Distill](2026-12-21-merge-once-then-distill.md) showed merged experts make a strong starting point for distillation. These papers improve that starting point.

## Links

[Knowledge distillation](knowledge-distillation.md)

## Update, 2026-12-27: the method now has a released checkpoint

The [Uni-Merge 10-in-1 card](https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1) credits CalibFlow and links 2612.38977, which updates the earlier note about differing method names. It fuses 10 specialists on Qwen4-35B-A3B into one checkpoint with GGUF files (Q4_K_M, 41 GiB). Card gains over base: SecEval 60.6 to 78.0, C-Eval 59.8 to 76.1, MATH-500 79.6 to 83.0. The "improved average" rows leave out losers: the three general benchmarks not listed fall about 1.3 points on average. Vendor numbers.
