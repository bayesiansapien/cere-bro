# Nested-MoE: one MoE checkpoint, eight deployable sizes (2612.37744)

**TL;DR.** A mixture-of-experts model (MoE, where each token uses a few of many sub-networks) must keep every expert in memory. Nested-MoE orders the experts so that every smaller model is a prefix of the larger one, then distills the sizes together. Half-capacity versions keep 93.0 to 98.4% of the teacher score across seven backbones.

<div class="dg-title">One checkpoint, eight sizes, no second set of weights</div>
<div class="dg-sub">Order the experts once. Every smaller model is a prefix of that list.</div>

```mermaid
flowchart LR
  M["Full MoE<br/><small>all experts, 65.4 GiB</small>"] --> O["Expert ordering<br/><small>drop least useful last-first</small>"]
  O --> N["Nested family<br/><small>1/16 up to full</small>"]
  N --> T["Joint distillation<br/><small>two sizes per step</small>"]
  T --> V["Verifier mask<br/><small>protects the smaller model</small>"]
  V -->|"update"| N
  N -->|"take a prefix"| E["Exported model<br/><small>half experts, 45.9% less memory</small>"]
  class M input
  class O,V loop
  class N,T core
  class E exit
  linkStyle 4 stroke:#f08c00,stroke-width:2px
  linkStyle 5 stroke:#2f9e44,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the original model, amber is a selection or gate, purple is the shared family and its training, green is what you deploy.</div>

## Mechanism
- **Stage 1, no training.** Experts are removed backward, one budget at a time. Scores include signed interactions between experts, and layer inputs are recomputed at each budget boundary. A constraint protects the experts that emit `</think>` and stop tokens. Calibration uses 300 traces.
- **Stage 2, joint distillation.** Each step samples two sizes and trains both on stored teacher answers. If the smaller model's answer passes a verifier, the larger model's direct gradients on the shared experts are masked. This stops the larger size from damaging a skill the smaller one already has. 125 updates, 15,965 prompts.
- **Export.** Take a prefix of the expert list and the matching router rows.

## Results
- Seven multimodal backbones (Qwen, GLM, DeepSeek; 128 to 512 experts per layer), nine benchmarks.
- Qwen3.5-35B-A3B needs 65.4 GiB in BF16. At half capacity it keeps 97.1% of the teacher score with 45.9% less weight memory.
- Beats width-sliced supernets by 10 to 36 points. Beats Sandwich KD on six of seven backbones.

## Gaps
Needs a deterministic verifier. Every layer keeps the same expert count. Weights are BF16 only, so stacking with quantization and KV compression is untested here.

## Relation to prior wiki
- **In tension with** [KEEP](2026-12-04-keep-dynamic-expert-sparsification.md) (12-04), which found static expert pruning collapses past about 50% because important experts differ by prompt. Nested-MoE is static and reports good results at 50%, after distillation. The disagreement is about whether recovery training removes the prompt dependence. Nobody has compared them on the same model.
- Concept page: [model pruning and sparsity](model-pruning-sparsity.md), [knowledge distillation](knowledge-distillation.md).

## Research angle
Per-request size selection is the open step. The family is already nested, so a router could choose a prefix length per query without loading a second model.

## Source
[arXiv 2612.37744](https://arxiv.org/abs/2612.37744) · raw: HuggingFace daily papers, `raw/huggingface/2026-12-23-nested-moe-learning-a-model-family-across-memory-budgets-fro.md`
