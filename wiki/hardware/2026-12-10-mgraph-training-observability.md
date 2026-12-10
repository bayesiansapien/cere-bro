# MGraph: finding what limits a training step

**TL;DR.** Speeding up one part of a large training run often does nothing, because the delay is somewhere else.

**Source:** [Paper](https://arxiv.org/abs/2612.11421) · [raw](../../raw/huggingface/2026-12-08-mgraph-a-multi-level-graph-based-system-for-observing-diagno.md)

<div class="dg-title">One graph explains where each training step waits</div>
<div class="dg-sub">Static plan first, live measurements pinned onto it.</div>

```mermaid
flowchart LR
  J["Job config<br/><small>static training schedule</small>"] --> G["Dependency graph<br/><small>all ranks</small>"]
  R["Runtime traces<br/><small>kernels, hardware telemetry</small>"] --> G
  G --> C["Critical path<br/><small>run, launch, wait time</small>"]
  C --> F["Fix or simulate<br/><small>what-if changes</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class J,R input
  class G,C core
  class F exit
```

<div class="dg-legend">Blue is input, purple is the model of the run, green is the action.</div>

## Relation to prior wiki

Training-side counterpart to the serving diagnostics tracked in [GPU kernels](gpu-kernels.md).

**What is it about?**
MGraph is a tool that watches large distributed training jobs and explains why a step takes as long as it does.

**What problem does it solve?**
Delays spread across devices. Kernel tracers are too heavy to run all the time, and coarse stage models miss overlaps.

**What's the core novelty?**
It builds a dependency graph of the whole job from its configuration, then aligns lightweight live traces and hardware readings onto it.

**Key takeaways**
- One timing model separates execution time, host launch delay and waiting.
- It is deployed in production training.
- Optimizations it guided raised effective per-GPU TFLOPs by over 15% cumulative.

**Gaps in the study**
It relies on the fixed schedule of synchronous training. We read the abstract only, so overhead figures are not checked.

**Industrial implication**
Teams can test a fix in simulation before spending cluster time on it.
