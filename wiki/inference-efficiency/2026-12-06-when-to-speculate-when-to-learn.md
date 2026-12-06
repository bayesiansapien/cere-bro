---
title: "When to Speculate, When to Learn: a controller for online self-evolving speculative decoding"
date: 2026-12-06
source: https://arxiv.org/abs/2612.00081
raw: ../../raw/kurate/2026-12-06-cs-ai.md
tags: [speculative-decoding, serving, vllm, sglang, online-learning, drafter]
---

# When to Speculate, When to Learn

**TL;DR.** Online training lets a speculative-decoding drafter (the small model that guesses tokens for the big one to check) adapt to live traffic, but every update runs on the same GPU that serves requests. The paper builds a controller that decides three things jointly: when to speculate at all, how much GPU time to give training, and when to stop training under a latency target. It maps attainable draft acceptance to serving throughput with a load-dependent frontier and calibrated learning curves, and prices both the future gain and the immediate cost in output tokens. At light load it trains on spare capacity. Under contention it trains only if the forecast net gain over the workload's remaining duration pays back. Kurate cs.AI top-20 (#8, ai_rating 5.5), absent from HuggingFace.

<div class="dg-title">Training is an investment with a payback period</div>
<div class="dg-sub">The controller trains only when the forecast tokens earned exceed the tokens given up.</div>

```mermaid
flowchart LR
  L["Live traffic<br/><small>load and workload type</small>"] --> C["Controller<br/><small>payback forecast in tokens</small>"]
  C -->|speculate| S["Draft and verify<br/><small>EAGLE-3 drafter</small>"]
  C -->|train| T["Drafter update<br/><small>uses serving GPU time</small>"]
  C -->|stop| X["Plain decode<br/><small>when speculation loses</small>"]
  T --> S
  S --> O["Throughput<br/><small>under latency target</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class L input
  class C loop
  class S,T core
  class O exit
  class X err
```

<div class="dg-legend">Blue is the traffic, amber the decision, purple the work, green the result, red the fallback.</div>

## Results
- Implemented in vLLM, ported to SGLang. 81 runs, EAGLE-3 drafters, three workloads, nine policies.
- Saturated throughput over static speculation: +18.0% (Qwen3-8B code), +87.7% (Qwen3-8B Chinese generation), +8.0% (Qwen3-30B-A3B code). Within 4.7% of the best evaluated policy on each workload.
- On Chinese traffic, switching speculation off cuts saturated throughput by 43.8% versus the full controller. On dense code, payback-based allocation cuts the mean training duty cycle from 16.0% to 6.7% at competitive throughput.
- Simulation over 35 unseen trace windows: a short-horizon variant is within 0.6% of the best simple policy in latency-constrained goodput.
- Limits shown by the authors: mixed traffic near the speculation break-even point, and short workload bursts that do not give drafter gains time to repay training.

## Relation to the wiki
- Answers the question left by [online draft co-training](2026-09-09-online-draft-co-training-speculative-rl.md): that line trained drafters online but did not price the serving cost of doing so.
- Pairs with [DStreamer](2026-12-05-dstreamer-spancast-speculative-drafters.md) (12-05), which removes the drafter's own KV cache. DStreamer shrinks what a drafter costs to run. This paper decides when it is worth updating one.
- Flagged on 12-03 as a Kurate-underrated pick; it is back in the weekly top 20.
- Concept page: [speculative decoding](speculative-decoding.md).

**Research angle.** The payback framing generalizes: any online adaptation on shared serving hardware (quantization recalibration, router retraining, cache policy learning) needs the same token-denominated ledger. Open: robustness of the forecast when workload duration is unknown, and interaction with MTP heads that need no separate drafter.
