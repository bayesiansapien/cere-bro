# Retraining the drafter after a fine-tune (SelfForge-35B on DGX Spark)

**TL;DR:** A fine-tune shifts a model away from its base, so the base model's speculative drafter stops guessing well. Ken Huang distilled a new DFlash2 drafter on the tuned model's own traces and reports 66.9 to 112.7 tok/s on one DGX Spark, with the target weights bit-identical.

<div class="dg-title">The big model stayed frozen, only the drafter was retrained</div>
<div class="dg-sub">A fine-tune had shifted the model, so the stock drafter stopped guessing well.</div>

```mermaid
flowchart LR
  T["Traces<br/><small>from the tuned model</small>"] --> D["New drafter<br/><small>distilled on them</small>"]
  D --> G["Draft tokens<br/><small>a block at once</small>"]
  G --> V["Frozen model<br/><small>verifies each guess</small>"]
  V --> O["Same output<br/><small>produced faster</small>"]
  class T input
  class G loop
  class D,V core
  class O exit
  linkStyle 3 stroke:#2f9e44,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is training data, purple is a model, amber is the guessing step, green is the result.</div>

## Claims
- Baseline 66.90 tok/s. Unaligned base-model DFlash2 drafter 76.70. Bundled multi-token prediction 101.28. Retrained drafter 112.67 average, 117.87 peak.
- Position-1 agreement with the big model rose 67.09% to 82.40%. Expected accepted length rose 2.18 to 2.79.
- 25 minutes of extraction plus training on the same box. Drafter quantized to 219 MiB (Q4_K_M).
- Lossy routes (dynamic MoE routing, heavier expert quantization) failed the C++17 and CUDA 13 compile gates.

## Caveats
One author, one machine, three prompts, greedy decoding, 768 output tokens. The full post is paid.

## Relation to prior pages
Extends [speculative decoding](speculative-decoding.md). DFlash2 is the drafter NVIDIA shipped with Muse Spark Open (10-16). DLite (10-20) showed drafters lose up to 80% of accepted length on long agent contexts; this is a second failure mode, weight drift.

**Source:** [post](https://kenhuangus.substack.com/p/how-i-used-recursive-self-improvement) (Gmail and RSS, `raw/rss/2026-12-19-agentic-ai-how-i-used-recursive-self-improvement-rsi-to-update-qwe.md`)
