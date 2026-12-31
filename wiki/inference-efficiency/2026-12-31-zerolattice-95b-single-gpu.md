# ZeroLattice: a 95B model inside one 32 GB gaming GPU

**TL;DR:** A model that needs 58 GB at 4-bit is squeezed to about 27 GB and decodes at 320 tokens per second on an RTX 5090.

**Source:** arXiv, surfaced on X (single source, author-measured)  
**Links:** [Paper](https://arxiv.org/abs/2612.47041) · [Code](https://github.com/EncodexLabs/ZeroLattice)

<div class="dg-title">Nothing leaves the card</div>
<div class="dg-sub">Most of the saving is in the expert weights, stored far below 4-bit.</div>

```mermaid
flowchart LR
  M["95B model<br/><small>58 GB at 4-bit</small>"] --> R["Rotate weights<br/><small>spreads out outliers</small>"]
  R --> V["Lattice codes<br/><small>experts near 2-bit</small>"]
  V --> G["32 GB GPU<br/><small>about 27 GB weights</small>"]
  G --> S["Shortlist words<br/><small>rescore only likely ones</small>"]
  G --> K["2-bit cache<br/><small>optional long context</small>"]
  S --> O["Decode<br/><small>320 tokens per second</small>"]
  K -->|misses| X["Lost facts<br/><small>at 1.0M and 1.5M</small>"]
  class M input
  class R,V,S loop
  class G core
  class O exit
  class K,X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the model, amber is a compression step, purple is the GPU, green is the output, red is where quality slips.</div>

## What it is
An inference engine (the program that runs a model) written for one model, Mistral 5 Nano. It is a 95.2B mixture-of-experts model (each token uses only a few specialist sub-networks, about 6.7B active parameters).

## Problem
The weights are 58 GB even at 4-bit. Putting part of them in system RAM drops speed to 3.3 tokens per second.

## Core novelty
It rotates each weight block with a fixed random transform, then stores experts as entries in a small shared codebook. It also scores the 262k-word vocabulary roughly first and recomputes exactly only the plausible words.

## Key takeaways
- Decode reaches 320 to 333 tokens per second, 1.58x to 1.64x llama.cpp on the same card.
- The vocabulary shortcut cuts that step from 0.475 to 0.259 ms with matching greedy outputs.
- AIME 2025 math is 93.33%. SWE-bench Verified (real code fixes) is 39 of 50 against 42 for llama.cpp, within noise.
- The default cache is lossless to 128k tokens. A 2-bit cache is 3.71x smaller and reaches 2M tokens.

## Gaps
The authors measured everything themselves. llama.cpp used a different quantization and cache format, so the speed ratio mixes engine and compression. The 2M result is one retrieval trial, and trials at 1.0M and 1.5M failed. Speed also depends on the setup: the long-context table shows 47.97 tokens per second at 128k with speculation on, in one trial.

## Implication
Sparse expert models plus recurrent layers are turning single-GPU serving of 100B class models into an engineering problem. Expect vocabulary shortlists to show up in general engines.

## Relation to prior wiki pages
Extends the 12-25 MFlashKV page (whole KV cache on an SSD, one RTX 5090) with the opposite choice: keep everything on the card and compress harder. The 2-bit cache sits next to the 2KB Token page (12-25, one int4 code shared across layers).

**Raw source:** `raw/twitter/feed/2026-12-31-morning.json (local capture, not published)`
