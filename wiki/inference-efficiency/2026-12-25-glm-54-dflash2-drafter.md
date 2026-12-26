# GLM-5.4-DFlash2: a released drafter for the looped 754B flagship

**TL;DR:** Red Hat released a 1.92B draft model for GLM-5.4, trained with the vLLM project's Speculators library. It proposes seven tokens per step.

<div class="dg-title">A 1.9B drafter for a 754B looped model</div>
<div class="dg-sub">The drafter reads five hidden layers of the big model and proposes seven tokens at a time.</div>

```mermaid
flowchart LR
  V["GLM-5.4<br/><small>754B verifier</small>"] --> H["Five layers<br/><small>hidden states</small>"]
  H --> D["DFlash2<br/><small>1.9B drafter</small>"]
  D --> T["Seven tokens<br/><small>proposed together</small>"]
  T --> C["Verify<br/><small>keep matching prefix</small>"]
  C -->|next step| V
  class V core
  class H input
  class D loop
  class T,C exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Purple is the big model, blue is what it shares, amber is the drafter, green is accepted output.</div>

## Key findings

- Mean acceptance length 6.41 on GSM8K, 5.98 on HumanEval, 3.87 on MT-Bench.
- Pooled SPEED-Bench acceptance length is 3.81, lowest on roleplay (2.96).
- The serving recipe uses an NVFP4 KV cache with sparse attention.

## Gaps

These are acceptance figures, not end-to-end speedups.

## Relation to prior work

Same drafter family whose fine-tune drift was shown on [12-20](2026-12-20-dflash2-drafter-realignment.md).

Concept page: [speculative-decoding](speculative-decoding.md)

Source: [link](https://huggingface.co/RedHatAI/GLM-5.4-DFlash2). Raw: `raw/twitter/feed/`
