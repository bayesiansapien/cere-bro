# VECD-MoE: repairing low-bit experts at runtime in MoE self-speculative decoding

**TL;DR:** MoE (mixture-of-experts) models can draft with low-bit copies of their own experts and verify with full-precision weights. Low-bit drafts get fewer tokens accepted. This paper finds about 90% of the remaining gap is arithmetic error inside the experts, not wrong routing, and patches it at runtime from what the verifier computes.

<div class="dg-title">Fix the draft's arithmetic using what the verifier just saw</div>
<div class="dg-sub">The full-precision pass already computes the right answer, so reuse it to correct the low-bit experts.</div>

```mermaid
flowchart LR
  P["Prompt<br/><small>shared KV cache</small>"] --> D["Low-bit draft<br/><small>4-bit routed experts</small>"]
  D --> V["Full verify<br/><small>BF16, checks tokens</small>"]
  V --> R["Residuals<br/><small>draft error per expert</small>"]
  R --> C["Runtime correction<br/><small>small low-rank patch</small>"]
  C -->|next step| D
  class P input
  class D,V core
  class R err
  class C loop
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is model passes, red is the measured error, amber is the correction loop.</div>

## Key findings

- VECD-MoE keeps a temporary low-rank correction per expert. It cuts draft-to-target KL divergence by 48 to 50% with zero permanent extra bits.
- Severe cross-prompt expert shift (Top-12 Jaccard 0.46) limits static mixed-precision allocation.
- 3-bit with compensation beats uniform 4-bit, and 4-bit beats uniform 5-bit.
- A fused Triton verify kernel emits outputs and residuals at 0.987x standard BF16 latency.

## Gaps

Diagnostic and headline results are on Granite-3.1-3B-A800M. No wall-clock speedup over a separate drafter is in the abstract.

## Relation to prior work

Extends the self-drafting line: [FuseSpec](2026-12-23-fusespec-self-speculative.md) (target drafts for itself via a LoRA). This one drafts with quantized experts instead.

Concept page: [speculative-decoding](speculative-decoding.md)

Source: [link](https://arxiv.org/abs/2612.40254). Raw: `raw/kurate/2026-12-25-cs-ai.md`
