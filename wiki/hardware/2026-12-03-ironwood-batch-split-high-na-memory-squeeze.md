---
title: "Ironwood Part 2 batch-split scheduling; High NA EUV first light; memory prices cancel Tesla's AI4.5; China trains on desktop GPUs"
date: 2026-12-03
source: https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/
raw: ../../raw/labs/2026-12-02-230221-labs.md
tags: [tpu, moe-training, communication-overlap, lithography, memory-supply, export-controls]
---

# Ironwood batch-split, High NA first light, and the memory squeeze

**TL;DR.**
- **Ironwood MoE training, Part 2 (Google Developers).** DeepSeek-V3 671B pretraining on 2,048 / 4,096 / 8,192 Ironwood (TPU7x) chips now reaches **4,997 / 4,790 / 3,689 tokens/s/chip at 57% / 55% / 45% EMFU** (effective model FLOPs utilization). Part 1 (12-02) left 8K chips stalled on communication because each chip held only one sequence per step. The fix is **batch-split scheduling**: (1) prefetch next layer's expert weights during the current layer; (2) split each chip's batch into two half-size microbatches; (3) interleave them one stage apart, so one microbatch's token dispatch hides under the other's attention or expert compute; (4) shift the next layer's first attention into the current layer's final combine. TensorCore and both SparseCores stay busy. This lets them raise expert parallelism to EP=16 over the X axis plus the two chiplets, with 2D FSDP over Y and Z and token and weight traffic on disjoint links. They also cut HBM by sizing ragged MoE buffers to the tokens that exist.
- **High NA EUV first light at Albany (IBM Research, 12-02).** The ASML High NA (0.55 numerical aperture, versus 0.33 for standard EUV) scanner at NY Creates' Albany center exposed its first wafer. It can print features in one exposure that otherwise need multipatterning, at the cost of smaller field size, shallower depth of focus and stochastic photon effects. IBM ties it to its stacked-transistor (nanostack) work.
- **Tesla cancels AI4.5 (The Information, 12-03).** Musk scrapped the next self-driving chip after memory bandwidth problems, ten days after cutting its planned memory from 32 GB to 24 GB because of high memory prices. Memory supply is now cancelling chip programs, not just repricing them.
- **China trains on NVIDIA desktop GPUs (The Information).** ByteDance and others link large numbers of consumer/desktop NVIDIA cards for training as the remote-access rule closed offshore rentals. Same day, Huang admitted under oath that some chips were diverted to China, and NVIDIA's general counsel reportedly contradicted him in a second hearing.
- **Meta near a ~375 MW, five-year TPU lease** from Crux, the Google-Blackstone venture, worth tens of billions (Bloomberg via The Information).
- **FP64 on FP4 tensor cores (ETH Zurich, Hoefler group, via social).** An optimization framework for Ozaki Scheme II emulation finds the fewest low-precision matmuls for INT8/FP8/FP6/FP4; on B300, FP64-on-FP4 runs up to 83x faster than native FP64. No paper link captured.

<div class="dg-title">Two half-batches hide each other's communication</div>
<div class="dg-sub">At one sequence per chip there is no compute to hide traffic under, so split the sequence and interleave.</div>

```mermaid
flowchart LR
  W["Weight prefetch<br/><small>next layer, SparseCore 1</small>"] --> A0["MB0 attention<br/><small>TensorCore busy</small>"]
  A0 --> D0["MB0 dispatch<br/><small>hidden under MB1 attn</small>"]
  D0 --> E0["MB0 experts<br/><small>while MB1 dispatches</small>"]
  E0 --> C1["MB1 combine<br/><small>under next MB0 attn</small>"]
  C1 --> R["8K chips<br/><small>3,689 tok/s/chip, 45% EMFU</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class W input
  class A0,E0 core
  class D0,C1 loop
  class R exit
```

<div class="dg-legend">Blue is prefetched weights, purple is compute, amber is communication hidden under the other microbatch, green is the result.</div>

## Relation to prior wiki pages
- **Gap filled:** the 12-02 Ironwood Part 1 summary ([summary](2026-12-02-ironwood-moe-gtc-dc-reinvent.md)) recorded 74% scaling efficiency from 2K to 8K chips and an exposed reduce-scatter, with Part 2 promising a batch-split schedule. Part 2 delivers it: at 2K chips per-chip throughput rose from Part 1's tuned 3,736 to 4,997 tok/s, and 8K chips now hold 3,689 tok/s/chip (74% of the 2K figure).
- **Same idea as DeepSeek's dual-microbatch overlap (DeepEP era)**: two microbatches whose compute and all-to-all alternate. Ironwood generalizes it to FSDP weight traffic plus EP token traffic on a 3D torus. The wiki's [compute-economics](compute-economics.md) thread (11-28 Trainium3) said each platform shapes MoE communication around its interconnect; this is the TPU answer.
- **Memory squeeze, third data point:** Aschenbrenner's leaked letter (12-02, memory as where acceleration shows in prices first), AMD securing 2027 memory supply with shortages warned through 2030 (social), and now Tesla cancelling a chip over memory. See [memory-hierarchy](memory-hierarchy.md).
- **FP64 emulation** extends the 11-14 cuBLAS Ozaki-II page ([summary](2026-11-14-cublas-ozaki-ii-and-glm53-two-stations.md)) from integer to FP4 tensor cores.

Sources: [Ironwood Part 2](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/) · [IBM High NA](https://research.ibm.com/blog/first-light-brings-high-na-euv-research-to-albany) · [Tesla AI4.5](https://www.theinformation.com/articles/tesla-cancels-ai-chip-vehicles-leaving-gap-hardware-roadmap) · [desktop chips](https://www.theinformation.com/articles/nvidias-desktop-chips-become-chinas-fallback-ai-training) · [Meta TPU lease](https://www.theinformation.com/briefings/meta-said-near-deal-lease-tpus-google-blackstone-venture) · raw: [labs](../../raw/labs/2026-12-02-230221-labs.md), [rss Tesla](../../raw/rss/2026-12-03-the-information-tesla-cancels-ai-chip-for-vehicles-leaving-a-gap-in-its.md)
