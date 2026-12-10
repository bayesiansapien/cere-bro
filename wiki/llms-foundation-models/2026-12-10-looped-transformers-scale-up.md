# Looped transformers keep scaling

**TL;DR.** Run the same layers twice and you buy depth without buying parameters. Now people are doing it to a reported 700B model.

**Source:** [Recurloop paper](https://arxiv.org/abs/2612.03907) · [Nanbeige4.3 post](https://x.com/vishalsingh2972/status/2130625783471460719) · [Looping thread](https://x.com/TheTuringPost/status/2130469357176467635)

<div class="dg-title">One set of layers, two passes</div>
<div class="dg-sub">Memory stays flat. Compute per token goes up.</div>

```mermaid
flowchart LR
  T["Token<br/><small>input embedding</small>"] --> L["Shared layers<br/><small>one copy of weights</small>"]
  L -->|loop again| L
  L --> O["Next token<br/><small>deeper computation</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T input
  class L core
  class O exit
```

<div class="dg-legend">Blue is input, purple is the reused layers, green is output.</div>

## Relation to prior wiki

Extends [looped transformers](looped-transformers.md) and [LoopMax](../inference-efficiency/2026-12-09-loopmax-looped-speculative-decoding.md).

**What is it about?**
A looped transformer reuses a stack of layers more than once per token.

**What problem does it solve?**
Bigger models need more memory. Looping adds depth from the same weights.

**What's the core novelty?**
Recurloop loops in two directions: within a token, and from one token's final state to the next.

**Key takeaways**
- Recurloop reports up to 2.39x FLOP efficiency (2.0x without repeating data) and 1.64x to 1.85x faster H100 training.
- Nanbeige4.3 (3B) runs 22 layers twice and reportedly matches a 32B model in 8GB of GPU memory.
- A reported Xiaomi MiMo variant reruns layers of a 700B MoE, adding 0.74% parameters, with 11-36% fewer generated tokens.

**Gaps in the study**
The two product numbers are secondhand posts. Each token costs more compute, so latency is the open cost. This is why LoopMax (12-09, speculative decoding for looped models, 9.9x) matters.

**Industrial implication**
Looping suits memory-bound devices first. It trades compute for memory, so it does not lower the compute bill.
