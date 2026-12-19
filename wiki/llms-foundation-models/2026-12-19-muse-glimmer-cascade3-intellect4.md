# Muse Glimmer 1.5, Nemotron-Labs Cascade-3, INTELLECT-4

**TL;DR.** Three open-weight releases aimed at local or cheap agentic work.

<div class="dg-title">Three routes to cheaper agents</div>
<div class="dg-sub">Compression, sparsity, recursion.</div>

```mermaid
flowchart LR
  A["Agent workload"] --> M["Glimmer<br/><small>4-bit, small cache</small>"]
  A --> C["Cascade-3<br/><small>3B active</small>"]
  A --> I["INTELLECT-4<br/><small>self-calling</small>"]
  class A input
  class M,C,I core
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- Muse Glimmer 1.5: 30B dense, Apache 2.0, DeepSWE 74.1 (Qwen4-35B-A3B 63.0), 1M+ tokens in 32 GB with 4-bit weights and compressed KV, DFlash-2 drafters.
- Cascade-3: 30B MoE, 3B active, Nemotron-3-Nano base, Cascade RL plus multi-domain OPD, SWE Verified 75.7.
- INTELLECT-4: 284B MoE, 13B active, DeepSeek-V4-Flash base, trained as a recursive language model; half-cost claim is the vendor's.
- All vendor numbers.

## Relation to prior wiki

Follows [Mistral 5 Nano and Flash](2026-12-18-mistral-5-nano-flash.md).

## Source

[Meta](https://research.meta.ai/blog/muse-glimmer-1-5), [NVIDIA](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B), [Prime Intellect](https://www.primeintellect.ai/blog/intellect-4/). Raw: `raw/labs/`, `raw/twitter/feed/`.
