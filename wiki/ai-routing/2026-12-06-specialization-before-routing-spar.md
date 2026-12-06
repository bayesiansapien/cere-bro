---
title: "Specialization Before Routing: router-free competition for Mixture-of-Experts (SPAR)"
date: 2026-12-06
source: https://arxiv.org/abs/2612.03136
raw: ../../raw/kurate/2026-12-06-cs-ai.md
tags: [moe, routing, expert-specialization, training]
---

# Specialization Before Routing (SPAR M@K)

**TL;DR.** Modern MoE language models (mixture of experts, where each token uses only a few sub-networks) train experts jointly with a sparse router mainly for compute efficiency. Prior work shows the routed expert is often not the best predictor for the tokens sent to it, because routing follows the geometry of hidden states, not expertise. Kariyama and Koyama train experts by router-free competition (SPAR M@K) and get a set where each expert beats the others in its own area. When each input is assigned to its best expert in hindsight, the collective predictive ability far exceeds an expert set trained the usual way. They test next-token prediction and downstream tasks. Kurate cs.AI #6 (ai_rating 4.5).

<div class="dg-title">Learn who is good first, then learn how to route</div>
<div class="dg-sub">The router no longer decides which expert gets to learn.</div>

```mermaid
flowchart LR
  X["Input<br/><small>token or sample</small>"] --> E["Experts compete<br/><small>no router in training</small>"]
  E -->|best M of K| W["Winners learn<br/><small>specialize by area</small>"]
  W --> H["Hindsight oracle<br/><small>best expert per input</small>"]
  H --> R["Router later<br/><small>learns to imitate it</small>"]
  R --> O["Sparse MoE<br/><small>serving-time routing</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class X input
  class E,W core
  class H,R loop
  class O exit
```

<div class="dg-legend">Blue is input, purple the experts, amber the routing step, green the deployed model. The final router stage is a reading of the abstract, not a confirmed design.</div>

## What it changes
- The headline number is "hindsight performance" (oracle assignment), not served accuracy. The abstract does not show that a deployable router recovers it, so the gap between oracle and learned routing is the open question.
- Supports a thread in the wiki: routing quality, not expert capacity, limits sparse models. See [coherent overlap MoE routing](2026-07-31-coherent-overlap-moe-routing.md) and [BEAM](2026-05-16-beam-binary-expert-activation-masking-moe.md).
- Cost angle: if experts are genuinely specialized, they can be loaded on demand (the SSD-offload engines like TokenWing in today's digest bet on exactly that predictability).

**Research angle.** Test whether a router trained on SPAR experts matches hindsight accuracy at the same active parameters, and whether specialization survives load-balancing losses that production MoE training uses.
