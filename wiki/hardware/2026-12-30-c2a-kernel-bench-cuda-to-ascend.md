# C2A-Kernel-Bench: agents port CUDA kernels to Huawei chips

**Source:** HuggingFace Daily Papers · [Paper](https://arxiv.org/abs/2612.44332) · [Code](https://github.com/TinyTigerPan/C2A-Kernel-Bench) · [Raw](../../raw/huggingface/2026-12-29-c2a-kernel-bench-benchmarking-continuous-kernel-evolution-fo.md)

**TL;DR:** A correct but untuned Huawei port runs at under 5% of the Nvidia speed. The best coding agents close much of that gap alone. 115 real tasks. An agent gets Nvidia GPU code (CUDA, or Triton, a Python kernel language) and must port and speed it up on Huawei Ascend 910B3 accelerators under a time limit.

<div class="dg-title">Getting it to run is the easy part</div>
<div class="dg-sub">Agents differ in what they do after the first passing version.</div>

```mermaid
flowchart LR
  S["CUDA or Triton<br/><small>source kernel</small>"] --> P["First port<br/><small>passes tests early</small>"]
  P --> H["Ascend hardware<br/><small>profile on real NPU</small>"]
  H --> E["Agent rewrites<br/><small>tiling, buffers, sync</small>"]
  E --> H
  E --> F["Fast kernel<br/><small>2.4 to 4x over first</small>"]
  E -->|budget ends| X["Slow but correct<br/><small>most variance here</small>"]
  class S input
  class P,E core
  class H loop
  class F exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the source, purple is the agent's code, amber is the hardware feedback loop, green is the win, red is the common shortfall.</div>

**What is it about?**
115 real tasks. An agent gets Nvidia GPU code (CUDA, or Triton, a Python kernel language) and must port and speed it up on Huawei Ascend 910B3 accelerators under a time limit.

**What problem does it solve?**
Ascend splits matrix and vector work into separate engines with manual memory and synchronization. A line-by-line translation is not enough, and earlier benchmarks stop at correctness.

**What's the core novelty?**
One wall-clock budget covers both porting and tuning, on real hardware, with matched Nvidia H100 baselines and blind checking.

**Key takeaways**
- The four best agents pass 91 to 97% of tasks and reach a first working version in 10 to 23% of the time budget.
- They then gain a further 2.41x to 4.05x (geometric mean) on the tasks they pass.
- Correct reference ports without tuning reach only 4.8% of H100 speed. The authors report that strong agents often beat the H100 baselines.

**Gaps in the study**
One Ascend generation. Cross-chip speed comparisons depend on how good the H100 baseline was. The abstract does not rank cost per port.

**Industrial implication**
The software lock-in that protects Nvidia is partly labor. Agents are now doing that labor, which matters while Chinese labs move to Ascend.

**Relation to prior wiki pages**
Third recent result on agent-written kernels, after the 12-16 InfraThon and Dragstrip work (agents optimizing GPU code). The new element is a non-Nvidia target under a time budget.
