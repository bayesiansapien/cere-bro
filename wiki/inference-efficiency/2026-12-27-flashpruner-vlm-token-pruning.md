# FlashPruner and LoFT: prune vision tokens, draft with early layers (2612.34850)

**TL;DR:** Vision-language models drown in image tokens. FlashPruner picks useful ones without reading attention maps, and LoFT trains the early layers to act as a draft model for faster decoding.

<div class="dg-title">One pruner speeds both reading and writing</div>
<div class="dg-sub">The early layers double as the drafter.</div>

```mermaid
flowchart LR
  V["Image tokens<br/><small>thousands</small>"] --> P["FlashPruner<br/><small>keeps about 10%</small>"]
  P --> E["Early layers<br/><small>draft next tokens</small>"]
  E --> F["Full model<br/><small>verifies drafts</small>"]
  F --> O["Answer<br/><small>faster both stages</small>"]
  class V input
  class P loop
  class E,F core
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is pruning, purple is the model, green is the result.</div>

## Key findings

- On MVBench, 10% of vision tokens keeps 96.8% relative accuracy, with 1.5x faster first token and 2x faster decoding.
- On Qwen3-VL-8B, first-token time falls 646.5 to 423.6 ms and decoding rises 59.5 to 116.7 tokens/s.
- Needs training. Tasks such as OCR degrade noticeably. No error bars.

## Relation to prior wiki

See [model pruning and sparsity](model-pruning-sparsity.md) and [speculative decoding](speculative-decoding.md). Ranked in the Kurate cs.LG weekly list (all scores tied, so rank carries no weight).

## Source

[arXiv 2612.34850](https://arxiv.org/abs/2612.34850) (Wang et al.).
