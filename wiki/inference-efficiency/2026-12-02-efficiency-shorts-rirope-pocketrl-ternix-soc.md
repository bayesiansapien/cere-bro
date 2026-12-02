---
title: "Efficiency shorts: RiRoPE sparse-attention positions, PocketRL on one RTX 5090, Ternix-9B on CPUs, SOC omni compression, ReSQue"
date: 2026-12-02
source: https://arxiv.org/abs/2611.37952
raw: ../../raw/huggingface/2026-12-01-native-position-reindexing-for-sparse-attention.md
tags: [sparse-attention, long-context, rl-training, quantization, token-compression, kv-cache]
signal: HuggingFace 12-01; PocketRL cross-source confirmed (HF + DAIR 11-27)
---

# Efficiency shorts, 2026-12-02

**TL;DR.** Five efficiency results from the 12-01 HuggingFace list. RiRoPE co-designs positions with sparse attention. PocketRL fits RL training of a 7B model onto one consumer GPU. Ternix-9B is a ternary model built for laptop CPUs. SOC shows simple attention-guided token selection beats elaborate omni-modal compression. ReSQue learns reusable queries to evict streaming-video KV.

<div class="dg-title">Sparse attention should see short distances, not original ones</div>
<div class="dg-sub">RiRoPE renumbers each query's selected keys so positions never exceed the attention budget.</div>

```mermaid
flowchart LR
  Q["Query<br/><small>at position 500K</small>"] --> SEL["Top-k selector<br/><small>sparse attention</small>"]
  SEL --> K["Selected keys<br/><small>scattered positions</small>"]
  K --> RI["Reindex<br/><small>consecutive, in order</small>"]
  RI --> ROPE["RoPE<br/><small>distance under budget</small>"]
  ROPE --> FK["Fused kernel<br/><small>rotation reuse</small>"]
  FK --> O["Long context<br/><small>90% at 8x length</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class Q,K input
  class SEL,RI loop
  class ROPE,FK core
  class O exit
```

<div class="dg-legend">Blue is data, amber the selection and renumbering, purple the encoding and kernel, green the result.</div>

## RiRoPE: native position reindexing (2611.37952)
- Sparse attention bounds how many keys a query reads but inherits dense positional encodings, so it still sees huge relative distances it was never trained on.
- RiRoPE gives each query's selected tokens consecutive positions (original order) during **training and inference**, so relative distances are capped by the attention budget. Query-dependent rotations would break rotated-key reuse; structure-aware rotation reuse plus fused kernels keep tensor-core matmuls.
- OLMo-3-7B continued pretraining: +6.14 RULER (74.10 to 80.24) and +4.40 HELMET at 64K over sparse attention with RoPE+YaRN. At 512K (8x training length) it keeps ~90% of its 64K RULER score. Native training beats inference-only reindexing (StreamingLLM-style) by 21.24 RULER points at 256K.
- Relation: complements Native Sparse Attention-style indexers already in the wiki ([attention-mechanisms](../llms-foundation-models/attention-mechanisms.md)) and the FCA "stair positions" trick (11-26), which also renumbered positions to stay in the trained range, at inference only.

## PocketRL (2611.37942): cross-source confirmed (HF + DAIR)
- RLVR (reinforcement learning with verifiable rewards) memory cut 84% for a 7B model. ActGRA projects each layer's gradient and optimizer state onto a basis fit to that layer's input activations by QR, keeping far more gradient than random projections (similar in spirit to GaLore).
- Weights stay 16-bit plus half a byte per weight carrying rounding error, so tiny updates are not lost; the same 16-bit weights serve inference.
- A competitive 7B trains in under 8 hours on one RTX 5090 for $4.71 (under 9% of comparable cost); 27B fits on four 5090s, with over 77% lower step cost. No CPU offload.

## Ternix-9B (2611.36480)
- Ternary weights with shared group and source scales, learned by online distillation from Qwen3.5-9B; table-lookup compute and parallel scheduling for CPUs.
- 50.16% mean score (76.9% of the BF16 teacher) from a 2.53 GB file; 32.19 tok/s on an Intel Core Ultra 5 laptop and 51.85 tok/s on Apple M6, across nine x86/ARM CPUs.
- Relation: a measured counterpart to Ternary Bonsai 2.5 (11-26, 54GB to 5.9GB with no linked eval). Ternix publishes the retention number Bonsai lacked: about a quarter of quality lost.

## SOC: Simple Omni Compression (2611.39519)
- Controlled tests show handcrafted audio-visual token selection (key frames, cross-modal pairing, extra scoring passes) has no consistent edge over the model's own attention saliency.
- SOC: uniform budget over time, salient plus diverse tokens per frame, question-token attention to refine visual context at the middle layer. Triton kernels, vLLM integration.
- Matches or beats six methods at 15-45% retention; 1.66x end-to-end speedup on a 30B-A3B model at 35% retention, while some elaborate methods run **slower than no compression**.

## ReSQue (2611.41446)
- Streaming video must evict KV before questions arrive. ReSQue learns head-level query vectors whose attention matches the average over calibration questions, then reuses them to score cached keys with no extra forward pass. Best or tied-best in 25 of 27 long-video settings.

See [kv-cache](kv-cache.md), [quantization](quantization.md), [rl-for-llms](../llms-foundation-models/rl-for-llms.md).
