# SAND: invoke reasoning only when two cheap drafts disagree (2612.35187)

**TL;DR.** Hybrid reasoning models can answer directly or think first. The authors tried 42 weight-space edits and steering vectors to move thinking-mode accuracy into non-thinking mode. None closed the gap (best: +2 points on GSM8K for Qwen3-1.7B, versus +8 for real reasoning). So they built SAND, a training-free decoder that produces two non-thinking drafts, one steered by a "thinking nudge", and calls full reasoning only when the drafts disagree.

<div class="dg-title">Disagreement is the routing signal</div>
<div class="dg-sub">Two cheap drafts decide whether the expensive path runs.</div>

```mermaid
flowchart LR
  Q["Query<br/><small>hybrid reasoning model</small>"] --> A["Draft A<br/><small>plain non-thinking</small>"]
  Q --> B["Draft B<br/><small>steered by thinking nudge</small>"]
  A --> G["Agree?<br/><small>compare answers</small>"]
  B --> G
  G -->|"yes"| O["Answer<br/><small>no reasoning tokens</small>"]
  G -->|"no"| R["Full reasoning<br/><small>thousands of tokens</small>"]
  R --> O
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class Q input
  class A,B core
  class G loop
  class O exit
  class R err
  linkStyle 4 stroke:#e03131,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is a cheap draft, amber is the gate, red is the costly path, green is the answer.</div>

## Key findings
- Across three hybrid models and two benchmarks (GSM8K, MATH-500), SAND closes 87 to 104% of the accuracy gap between modes while generating up to 41% fewer tokens than reasoning.
- Savings shrink on models with larger thinking gaps, because more queries trigger reasoning.
- QuickSAND, a hardware-aware version for Apple silicon, runs 1.4 to 2.9x faster than reasoning.

## Relation to the wiki
- A per-query routing rule with no trained router: agreement between two samples as the confidence signal. Related to [test-time compute allocation](test-time-compute-allocation.md) and the calibration thread (Cameron Wolfe's decision-model post, 12-22: routers need calibrated confidence).
- Contrast with the CMU claim circulating on X (12-22) that longer thinking mostly polishes the first idea: SAND avoids the long think entirely when it is not needed.

## Research angle
- Only math benchmarks with checkable answers. Agreement on open-ended tasks needs a different comparator.
- Small models (Qwen3-1.7B scale). Does the nudge direction exist in larger hybrids?

Source: [HuggingFace](https://huggingface.co/papers/2612.35187) · [arXiv](https://arxiv.org/abs/2612.35187) · code: github.com/johnhalloran321/sand-steer
