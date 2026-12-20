# KernelRank: LLM kernel optimization across GPU, PPU and NPU

**TL;DR:** A benchmark that asks eight LLMs to speed up 20 compute kernels on an NVIDIA GPU, Zhenwu 810E (a PPU, a parallel processing unit) and Huawei Ascend 950PR under one protocol. Language-model operators gain most, and Ascend is much the hardest.

<div class="dg-title">The same search loop, three chips, very different payoffs</div>
<div class="dg-sub">Models propose kernels, a tester checks and times them, and the chip decides how much is won.</div>

```mermaid
flowchart LR
  K["Kernel task<br/><small>20 real operators</small>"] --> M["LLM writes<br/><small>80 tries each</small>"]
  M --> C["Check + time<br/><small>must stay correct</small>"]
  C -->|retry| M
  C --> G["NVIDIA GPU<br/><small>most wins</small>"]
  C --> Z["Zhenwu 810E<br/><small>passes, often slower</small>"]
  C --> A["Ascend 950PR<br/><small>hardest to win</small>"]
  class K input
  class M core
  class C loop
  class G exit
  class Z,A err
  linkStyle 2 stroke:#f08c00,stroke-width:2px
  linkStyle 3 stroke:#2f9e44,stroke-width:2px
  linkStyle 4,5 stroke:#e03131,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the task, purple is the model, amber is the test loop, green wins most, red struggles.</div>

## Claims
- 20 tasks, 114 configurations, 80 counted candidates per model, task and device. Baseline is PyTorch eager on the same device.
- Mean latency savings on language-model operators: 66.6% GPU, 59.8% Zhenwu, 34.9% Ascend. Video: 25.2%, 14.2%, 5.2%.
- GPU: 151 of 160 model-task pairs pass retest, 141 beat eager. Ascend: 100 pass, 54 beat.
- The first 20 candidates capture about 90% of final savings on GPU and Zhenwu, 64% on Ascend.
- Model A reaches speedup comparable to leader Model N at about 40% of the estimated API cost.

## Caveats
Operator latency only, not end-to-end. Eager is an easy baseline. Two models are anonymized.

## Relation to prior pages
Extends [GPU kernels](gpu-kernels.md). OpenAI and Etched (12-19) reported a model-written attention kernel at 97% of one new chip's ceiling; KernelRank shows that result will not transfer evenly across accelerators. Pairs with the 12-13 NVIDIA audit (5.9% of passing AI-written kernels had memory or thread-safety bugs).

**Source:** [arXiv 2612.24105](https://arxiv.org/abs/2612.24105) · Kurate cs.AI leaderboard (`raw/kurate/2026-12-20-cs-ai.md`)
