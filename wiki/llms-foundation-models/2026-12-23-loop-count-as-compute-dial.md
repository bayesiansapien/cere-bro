# Loop count as a compute dial: Dory 2.0, GLM-5.4 and looped self-assessment

**TL;DR.** A looped transformer runs the same layers several times, adding depth without adding weights. Three releases now measure what that buys. NVIDIA exposes loop count per request, Z.ai ships a 754B looped flagship as open weights, and a study finds extra loops also make a model's confidence better calibrated.

<div class="dg-title">Loop count becomes a dial you set per request</div>
<div class="dg-sub">The weights stay the same size. Only the number of passes changes.</div>

```mermaid
flowchart LR
  Q["Request<br/><small>prompt plus loop setting</small>"] --> B["Shared block<br/><small>24 layers, same weights</small>"]
  B -->|"loop again"| B
  B -->|"one loop"| D["Draft tokens<br/><small>cheap guesses</small>"]
  D --> V["Deeper check<br/><small>more loops verify</small>"]
  B -->|"last loop"| K["KV cache<br/><small>one loop's footprint</small>"]
  V --> A["Answer<br/><small>better, fewer tokens</small>"]
  K --> A
  class Q input
  class B core
  class D,V loop
  class K,A exit
  linkStyle 1 stroke:#f08c00,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the reused layers, amber is drafting and checking, green is what is kept or returned.</div>

## Dory 2.0 4B (NVIDIA)

| Loops | AIME 2025 | SWE-bench Verified | Terminal-Bench 2.1 |
|---|---|---|---|
| 1 | 74.8 | 47.1 | 14.5 |
| 2 | 91.4 | 61.5 | 25.8 |
| 3 | 93.2 | 64.1 | 30.8 |
| 4 | 94.6 | 65.5 | 30.1 |

- Most of the gain arrives with the second loop.
- Keeping only the last loop's KV cache (stored attention state) holds memory at the one-loop size.
- It drafts at one loop and verifies deeper.
- By Turing Post's reading, two loops use 34% fewer output tokens and cost less per solved task on 10 of 13 benchmarks. Four loops use 44% fewer, but are cheaper on only 6 of 13.
- Qwen3.6-35B-A3B still leads on Terminal-Bench (43.4) and GPQA (85.4 against 75.6).

## GLM-5.4 (Z.ai)
754B open weights under a custom licence, with SGLang, vLLM and Transformers support. A mechanism thread on X says it stores 78 layers and runs 106. The card text we captured does not state this. The card's claim of 2T to 3T-class intelligence is the vendor's own.

## Looping and self-assessment (2612.36998)
- Tested on VarLoop (26.4B total, 3.4B active) at one to five loops and three reasoning efforts.
- Going from one loop to two costs 8.6% more and cuts calibration error (ECE, the gap between stated confidence and accuracy) by 6.3 points. AUROC, the ability to rank right answers above wrong ones, rises only 1.3 points.
- Five loops at low effort and one loop at high effort cost about the same. Five loops are better calibrated (22.3 against 30.3).
- Longer written reasoning can raise confidence in wrong answers. The model stays overconfident throughout.
- Cost is estimated as tokens times layers, not measured latency.

## Relation to prior wiki
- [OmegaLoop](2026-12-22-omegaloop-deep-looping.md) (12-22, trains loops so each helps, tested at 0.46B active) asked for evidence at 7B or more active parameters. **Still open.** Dory is 4B and used a different training method.
- Prior: [LoopMax](../inference-efficiency/2026-12-09-loopmax-looped-speculative-decoding.md), [final-loop mixtures](2026-12-08-final-loop-mixtures.md), [scale-up](2026-12-10-looped-transformers-scale-up.md).
- Concept page: [looped transformers](looped-transformers.md). Confidence links to [LLM routing](../ai-routing/llm-routing.md).

## Research angle
Test two-loop confidence as a routing signal: spend loops three and four only when confidence is low. The 1.3-point AUROC gain suggests it may be weak, since escalation depends on ranking, not calibration.

## Source
[Dory 2.0 card](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) · [paper](https://arxiv.org/abs/2610.12582) · [GLM-5.4 card](https://huggingface.co/zai-org/GLM-5.4) · [self-assessment paper](https://arxiv.org/abs/2612.36998) · [Turing Post thread](https://x.com/TheTuringPost/status/2135927402740281722)
