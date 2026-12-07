# QWER: quantized weights and errors in reasoning at three bits

**Source:** [arXiv:2612.01177](https://arxiv.org/abs/2612.01177) · raw: [Kurate cs.LG](../../raw/kurate/2026-12-07-cs-lg.md)

**TL;DR.** A 3-bit GPTQ version of Qwen3-4B-Thinking, calibrated on its own reasoning traces, drops from 77.5% to 55.0% on AIME 2025 while output length changes only +3.1% (interval includes zero). Cost per correct answer rises 45% in tokens, almost entirely from fewer solves.

<div class="dg-title">Fewer correct answers, not longer ones, drive the cost</div>
<div class="dg-sub">The attempted repair narrows the output gap but has not been tested on accuracy.</div>

```mermaid
flowchart LR
  M["Full model<br/><small>Qwen3-4B-Thinking</small>"] --> Q["3-bit GPTQ<br/><small>calibrated on own traces</small>"]
  Q --> A["Accuracy<br/><small>77.5 falls to 55.0</small>"]
  Q --> L["Output length<br/><small>up 3.1%, not significant</small>"]
  A --> C["Cost per solve<br/><small>45% more tokens</small>"]
  Q --> W["KL reweighting<br/><small>weight where outputs diverge</small>"]
  W --> K["Smaller divergence<br/><small>about 7%, accuracy untested</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class M input
  class Q core
  class W loop
  class L,K exit
  class A,C err
```

<div class="dg-legend">Blue is the original, purple the compressed model, amber the repair, green what held, red the damage.</div>

## Key claims
- Drop of 22.5 points, 95% bootstrap interval 10.8 to 35.0 (30 problems, 4 samples each).
- First reweighting design failed its pre-specified holdout test (weights concentrated on about 3% of tokens).
- A KL-only retry cut holdout divergence against GPTQ by 6.7% and 7.3%. Accuracy recovery is untested.

## How it relates to prior wiki pages
- Tests the premise, cited by the paper from recent work, that low-bit models also write longer. Here length barely moves.
- Cautions [QDA](2026-11-20-qda-agent-quantization-design.md)-style searches that score recipes by output KL: small KL gains need an accuracy check.
- Concept page: [quantization](quantization.md).

## Gaps
Single model, single benchmark, 30 problems.
