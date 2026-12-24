# WorkX: per-turn routing between a laptop model and the cloud (2612.36899)

**TL;DR.** Alibaba AMAP built a desktop agent that sends each user turn to an on-device or a cloud model. It cuts cloud tokens by 42.61%, but the composite score drops from 95.53 to 86.44. The more useful finding is why token savings and quality do not track the share of local turns.

<div class="dg-title">The router picks a model for each turn, but not the price of switching</div>
<div class="dg-sub">Easy turns stay on the laptop. History is shared, working context is not.</div>

```mermaid
flowchart LR
  Q["User turn<br/><small>one step of a chat</small>"] --> R["Classifier<br/><small>reasoning plus tool need</small>"]
  R -->|"easy"| S["On-device model<br/><small>quantized, drafts tokens</small>"]
  R -->|"hard"| C["Cloud model<br/><small>paid tokens</small>"]
  H["Shared history<br/><small>what was already done</small>"] --> S
  H --> C
  S --> A["Result<br/><small>42.61% fewer cloud tokens</small>"]
  C --> A
  A -->|"next turn"| H
  class Q,H input
  class R loop
  class S,C core
  class A exit
  linkStyle 1 stroke:#2f9e44,stroke-width:2px
  linkStyle 2 stroke:#e03131,stroke-width:2px
  linkStyle 7 stroke:#f08c00,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input and shared state, amber is the routing decision, purple is a model, green is the result.</div>

## Mechanism
- An on-device classifier scores each turn on reasoning complexity and expected tool use.
- Both models share one execution history. Each keeps its own working context, backed by a hierarchical prefix cache.
- On-device serving combines mixed-precision quantization, speculative decoding and thermal control.

## Results
- Nine simulated multi-turn conversations: 42.61% fewer cloud tokens, 38.05% lower estimated API charges, composite 95.53 to 86.44.
- On-device decode is 2.83x faster (LFM3-1.7B) and 3.40x faster (MiniCPM-V-4.7-35B-A3B) than BF16.
- Runs with the same share of local turns save very different amounts of tokens.
- A model that takes over can ignore earlier decisions even when they are in its context.

## Gaps
Nine conversations is tiny, and they are simulated. The router looks at the current turn only. It does not price what a weak local turn costs later.

## Relation to prior wiki
- **Extends** [three types of cost-aware routing](2026-12-10-three-types-cost-aware-routing.md) and the 12-16 [delegation result](2026-12-16-delegation-beats-routers-and-decision-models-go-frontier.md) into a shipped local-plus-cloud system.
- **Echoes** [Frames](../inference-efficiency/2026-12-21-frames-prompt-cache-cost.md) (12-21, cache writes stayed 54 to 68% of input spend despite an 89.9% hit rate): counting turns or hits misses where the money goes.
- Concept page: [LLM routing](llm-routing.md).

## Research angle
Train the router on trajectory outcome: predicted future cloud tokens and final score, given that this turn runs locally.

## Source
[arXiv 2612.36899](https://arxiv.org/abs/2612.36899) · raw: HuggingFace daily papers, `raw/huggingface/2026-12-23-workx-a-privacy-first-and-cost-efficient-ai-assistant.md`
