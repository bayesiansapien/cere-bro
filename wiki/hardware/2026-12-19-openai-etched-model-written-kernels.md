# OpenAI x Etched: model-written kernels for unseen silicon

**TL;DR.** Models given chip documentation wrote and tuned inference kernels to near the roofline.

<div class="dg-title">Measure, compare, rewrite</div>
<div class="dg-sub">A closed loop over kernel code.</div>

```mermaid
flowchart LR
  D["Docs"] --> W["Write<br/><small>kernel</small>"]
  W --> R["Run<br/><small>measure</small>"]
  R --> C["Roofline<br/><small>gap left?</small>"]
  C --> W
  C --> S["Ship<br/><small>97%</small>"]
  class D input
  class W,R core
  class C loop
  class S exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- Kimi-K3 Gated MLA kernel: 97% of roofline in 28 hours, cosine above 0.999.
- Tuned code: prefill +14.2% in 30 hours.
- DeepSeek-V3.1 decode +27%/+49%/+116% at C=1/16/256 (KL up to 0.015); Kimi KDA decode +21.25% at C=8.
- Vendor-run; no absolute throughput, price or power.

## Relation to prior wiki

Automates the kernel work recorded on [GPU kernels](gpu-kernels.md) (ScaleShift 12-18). Contrasts with [Anthropic's research safeguards](../responsible-ai/2026-12-19-anthropic-pretraining-research-blocks.md), which limit kernel gains.

## Source

[OpenAI](https://openai.com/index/faster-inference-with-etched/). Raw: `raw/labs/2026-12-19-103514-labs.md`.
