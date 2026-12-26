# Online error compensation for 4-bit MoE self-speculation

**Date:** 2026-12-24 · **Source:** [arXiv 2612.40254](https://arxiv.org/abs/2612.40254) (Kurate cs.AI) · **Raw:** `raw/kurate/2026-12-26-cs-ai.md`

**TL;DR.** In quantized self-speculation for MoE models, about 90% of the remaining acceptance gap after KV sharing comes from expert numerical error, not routing mismatch. A runtime compensator learns that error from verified tokens.

<div class="dg-title">The draft learns its own rounding error from the verifier</div>
<div class="dg-sub">Verified tokens supply a free correction signal for each busy expert.</div>

```mermaid
flowchart LR
  T["MoE model<br/><small>shared KV cache</small>"] --> D["4-bit draft<br/><small>cheap experts</small>"]
  D --> V["Full verify<br/><small>one fused kernel</small>"]
  V --> R["Residuals<br/><small>exact quantization error</small>"]
  R --> C["Compensator<br/><small>small temporary correction</small>"]
  C -->|next draft| D
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class T input
  class D core
  class V loop
  class R err
  class C exit
```

<div class="dg-legend">Blue is the model, purple is drafting, amber is verification, red is error, green is the repair.</div>

## Key claims

- Draft-target KL divergence down 48 to 50%.
- Expert use shifts a lot between prompts (Top-12 Jaccard 0.46), so static mixed precision fails.
- Stacked with ProQuant and Hadamard-Clip, 4-bit beats uniform 5-bit and 3-bit beats uniform 4-bit.
- A fused Triton verify kernel emits BF16 outputs and residuals at 0.987x BF16 latency.
- Accepted length +0.51 to +0.53 at temperature 0.6, 13 of 16 wins.
- Gap: one model, Granite-3.1-3B-A800M.

## Relation to prior work

Adds a numerical-error diagnosis to the [speculative decoding page](speculative-decoding.md). [FuseSpec](2026-12-23-fusespec-self-speculative.md) (self-drafting in one pass) removed the second model; this asks what limits a low-bit self-draft.

## Links

[Speculative decoding](speculative-decoding.md) · [Quantization](quantization.md)
