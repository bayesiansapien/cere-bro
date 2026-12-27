# ESPA: trillion-parameter models on consumer devices (2612.29160)

**TL;DR.** Expert caching across the memory hierarchy plus log-structured context runs very large MoE models locally.

<div class="dg-title">Move less data</div>
<div class="dg-sub">Weights, context and search each save.</div>

```mermaid
flowchart LR
  U["Request"] --> F["FusedSearch<br/><small>one lookup</small>"]
  F --> L["Log context<br/><small>reuse cache</small>"]
  L --> M["LUMI<br/><small>expert cache</small>"]
  M --> O["Answer"]
  class U input
  class F,L,M core
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the mechanism, amber is a decision, green is the result, red is failure.</div>

## Key findings

- 1.6T model on a 24 GB GPU laptop; 748B on a 12 GB phone.
- Up to 15x faster decode than oMLX; follow-up TTFT 3 s to under 0.1 s; retrieved text 6.3x smaller.
- No absolute tokens/sec in the abstract.
- Update 2026-12-27: the laptop also has 192 GB of RAM and decodes at about 2.07 tokens per second.

## Relation to prior wiki

Extends the NVMe expert-streaming line (kimi-k3-in-c, 09-12) recorded on [memory hierarchy](../hardware/memory-hierarchy.md).

## Source

[arXiv 2612.29160](https://arxiv.org/abs/2612.29160). Raw: `raw/huggingface/`.
