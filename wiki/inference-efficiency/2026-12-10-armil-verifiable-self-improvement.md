# Armil: a model that tunes its own serving stack

**TL;DR.** Throughput went up 10x, and the part that made it safe was a second program that refused to trust the first.

**Source:** [Paper](https://arxiv.org/abs/2612.11567) · [raw](../../raw/huggingface/2026-12-09-armil-verifiable-recursive-self-improvement-of-ai-infrastruc.md)

<div class="dg-title">No version is promoted on the optimizer's own word</div>
<div class="dg-sub">The verifier is independent of the thing being improved.</div>

```mermaid
flowchart LR
  O["Optimizer<br/><small>edits own execution stack</small>"] --> C["Candidate<br/><small>new version</small>"]
  C --> V["Aritheia<br/><small>independent operator checks</small>"]
  V -->|fail| X["Rejected<br/><small>faulty change blocked</small>"]
  V -->|pass| P["Controller<br/><small>promotes version</small>"]
  P --> O
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class O,C core
  class V loop
  class P exit
  class X err
```

<div class="dg-legend">Purple is the optimizer, amber is verification, green is promotion, red is rejection.</div>

## Relation to prior wiki

Adds a verification gate to agent-run serving optimization. See [GPU kernels](../hardware/gpu-kernels.md).

**What is it about?**
Armil lets a self-hosted model improve the software it runs on, one verified version at a time.

**What problem does it solve?**
Self-optimization can introduce quiet numerical errors. Those corrupt the baseline and make later repairs impossible.

**What's the core novelty?**
Each version is checked operator by operator by a separate verifier before an automated controller promotes it.

**Key takeaways**
- DeepSeek V4.1 Flash on eight GPUs improved its own stack across 11 versions with a 1M context kept.
- Throughput rose 10.17x, from 75.4 to 766.5 correct answers per minute at concurrency 128.
- On a controlled test, four faulty candidates passed output tolerance checks but failed the verifier.
- Across three generations, replay screening alone promoted a faulty backward kernel.

**Gaps in the study**
One model, one rig, adaptive trial lengths. The starting stack's quality decides how impressive 10x is, and the abstract does not say how tuned it was.

**Industrial implication**
Agent-driven kernel and serving work needs a numerical verifier as a release gate, not just passing outputs. NVIDIA's new [NCCL 2.32 diagnostics](https://developer.nvidia.com/blog/solve-nccl-communication-issues-faster-with-runtime-diagnostics/) (one stale config file slowed a 512-rank job by 30%) and [MGraph](https://arxiv.org/abs/2612.11421) (a training bottleneck tracer, over 15% more effective throughput in production, Kurate cs.AI #16 and HF, cross-source confirmed) are the observability half of the same need.

**Research angle.** Report the same loop against an expert-tuned vLLM or SGLang baseline. [RSI-Exam](https://arxiv.org/abs/2612.12838), a new benchmark of 80 research tasks scored on hidden inputs, finds the best system averages 48.7 where the human-measured reference is 60.
