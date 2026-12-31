# GeoExperts: route each address to a small regional adapter

**TL;DR:** One 4B model plus swappable regional adapters cuts median geocoding error from 49.85 km to 1.44 km.

**Source:** HuggingFace Daily Papers  
**Links:** [Paper](https://arxiv.org/abs/2612.41775)

<div class="dg-title">A tiny classifier picks the expert</div>
<div class="dg-sub">One shared backbone, ten regional adapters, two model calls.</div>

```mermaid
flowchart LR
  Q["Address<br/><small>or plain description</small>"] --> S["Rewrite expert<br/><small>text into address</small>"]
  Q --> C["Classifier<br/><small>ten address systems</small>"]
  S --> C
  C -->|picks| E["Regional adapter<br/><small>small LoRA weights</small>"]
  B["Shared 4B model<br/><small>one copy in memory</small>"] --> E
  E --> P["Coordinates<br/><small>latitude and longitude</small>"]
  C -->|wrong region| X["Large error<br/><small>cannot recover</small>"]
  class Q input
  class S,B core
  class C,E loop
  class P exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the query, purple is a base model or rewrite model, amber is the routing step, green is the answer, red is a routing mistake.</div>

## What it is
Geocoding turns an address into map coordinates. GeoExperts does it with a small language model and no map service at run time.

## Problem
Commercial APIs cost money and add dependencies. One small model handles the world's address formats poorly.

## Core novelty
It splits the world by how addresses are written, not by geography alone. A classifier sends each query to one LoRA adapter (a small add-on set of weights) on a shared Qwen3.5-4B. Plain language queries first pass through a rewrite expert that sits on a separate base model.

## Key takeaways
- Median error on structured addresses falls from 49.85 km to 1.44 km.
- It returns an answer every time. The OpenCage API does so for 68.16% of the test.
- The classifier that does the routing passes 95% accuracy after supervised training.
- APIs still win on median error (OpenCage 0.00 km) and within 5 km (75.42% against 70.50%). GeoExperts wins within 25 km (83.40% against 75.76%).
- Plain language queries stay hard, with a median error of 806 km.

## Gaps
The authors built the training data and the benchmark. The paper gives no full routing accuracy table and no money cost, only throughput (about 75% of the OpenCage rate on four A40 GPUs).

## Implication
Classifier plus adapters is a cheap routing pattern for any task with natural partitions: one base model for the structured path, many specialists.

## Relation to prior wiki pages
A static, rule-like counterpoint to SpeedCUA (12-30, escalation learned by self-play). Cast (12-30, placement by predicted cache survival) suggests adapter routing should also watch which adapters are warm.

**Raw source:** [2026-12-30-geoexperts-scaling-global-geocoding-with-region-aware-lora-e.md](../../raw/huggingface/2026-12-30-geoexperts-scaling-global-geocoding-with-region-aware-lora-e.md)
