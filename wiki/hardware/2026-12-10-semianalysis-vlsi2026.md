# VLSI 2026: backside power, 1000-layer flash and 3D DRAM

**TL;DR.** A three-company prototype wants twice HBM's bandwidth by drilling through the whole DRAM stack at once. So far it has run at 10 MHz.

**Source:** [Article](https://newsletter.semianalysis.com/p/vlsi2026) · [raw](../../raw/rss/2026-12-10-semianalysis-tsmc-a16-vs-intel-18a-p-samsung-sf2p-high-na-euv-stitch.md)

<div class="dg-title">Build the DRAM stack first, drill once</div>
<div class="dg-sub">HBM puts vias into every layer before stacking. This flips the order.</div>

```mermaid
flowchart LR
  W["DRAM wafers<br/><small>thinned to 3 µm</small>"] --> S["Stack eight<br/><small>onto logic base die</small>"]
  S --> V["Drill once<br/><small>shared vertical vias</small>"]
  V --> M["Vertical micro-banks<br/><small>data drops to base</small>"]
  M --> T["Target<br/><small>about 2x HBM bandwidth</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class W input
  class S,V,M core
  class T exit
```

<div class="dg-legend">Blue is the starting wafers, purple is the process, green is the stated target.</div>

## Relation to prior wiki

Roadmap context for [memory hierarchy](memory-hierarchy.md).

**What is it about?**
SemiAnalysis reports from VLSI, the conference on chip technology a few years from market.

**What problem does it solve?**
Scaling now depends on power delivery and stacking more than on shrinking transistors. This shows where each foundry and memory maker is going.

**What's the core novelty?**
TSMC's A16 moves power wiring to the back of the wafer and connects it directly to transistors. In memory, SAIMEMORY (backed by SoftBank, with Intel, PSMC and AP Memory) shows the drill-once 3D DRAM tied to Intel's Z-Angle Memory effort.

**Key takeaways**
- TSMC simulates 8-10% higher frequency or 20% lower power for A16, with volume production slated for Q4 2026.
- SAIMEMORY targets about 2x HBM bandwidth at under 0.7 pJ per bit.
- Kioxia and Samsung showed 1000-layer-class NAND by bonding wafers. Samsung's version is exploratory and gives no cost reduction yet.
- TSMC reiterated it will not use High-NA EUV (the newest lithography tool) before 2029, citing cost.

**Gaps in the study**
The DRAM prototype has run only at 10 MHz, far below the GHz range needed, and results cover three of eight layers. SemiAnalysis says it wants working devices first.

**Industrial implication**
HBM stays the memory that matters for inference this cycle. Alternatives are real research, not supply.

**Research angle.** Serving papers should model what a memory with 2x bandwidth but different bank structure does to KV cache layout. Nobody has.
