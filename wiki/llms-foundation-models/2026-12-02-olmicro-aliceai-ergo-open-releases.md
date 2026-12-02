---
title: "Open releases: Ai2 Olmicro (80% Gated DeltaNet), Yandex AliceAI 80B-A3B, Amazon Ergo, DR Tulu 2"
date: 2026-12-02
source: https://allenai.org/blog/olmicro
source2: https://arxiv.org/abs/2611.34529
raw: ../../raw/labs/2026-12-02-173110-labs.md
tags: [hybrid-architectures, linear-attention, moe, open-weights, kv-cache, deep-research-agents]
signal: AI lab watcher (Ai2, HF repos), HuggingFace 12-01 (AliceAI, cross-source with DAIR), The Decoder / The Information (Ergo)
---

# Open releases, 2026-12-02

**TL;DR.** Four open releases matter for efficiency and architecture. **Olmicro** (Ai2) is five fully open base models from 275M to 2.7B, built 80% from Gated DeltaNet recurrent layers (fixed-size state, no growing KV cache) and 20% full attention, with no positional encoding and 64K context. At 65K tokens the 2.7B model needs **1.55 GiB** of context memory versus 7.50 GiB for an equivalent all-attention model, less than its own weights. It matches SmolLM3 3B on OlmoBaseEval (56.5 vs 56.7) with under half the tokens, and ships 1,707 checkpoints. **AliceAI-Foundation-80B-A3B** (Yandex, Apache 2.0) mixes Kimi Delta Attention with full attention, uses Attention Residuals and Muon, trains on 17.5T tokens with agent trajectories in pretraining, and beats DeepSeek-V4-Flash-Base (284B/13B active) on Russian factual benchmarks. **Amazon Ergo** is an open-weight agentic model pitched as the US answer to Kimi K3.1 Pro (DeepSWE 74.2%, FrontierSWE v2 31.5%), but providers above $20M revenue need a separate license. **DR Tulu 2** (Ai2) is a 4B pure-RL deep research agent trained in simulated BM25 search environments for $17.52 of search API cost versus $4,548 live.

<div class="dg-title">Four recurrent layers for every attention layer</div>
<div class="dg-sub">Olmicro's context memory stays below its weight size at 65K tokens.</div>

```mermaid
flowchart LR
  I["Tokens<br/><small>64K context, NoPE</small>"] --> G1["4x Gated DeltaNet<br/><small>fixed-size state</small>"]
  G1 --> A["1x full attention<br/><small>growing KV</small>"]
  A --> G2["repeat block<br/><small>80/20 mix</small>"]
  G2 --> O["2.7B model<br/><small>1.55 GiB at 65K</small>"]
  A -.->|all-attention twin| X["7.50 GiB<br/><small>at 65K</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class I input
  class G1,A,G2 core
  class O exit
  class X err
```

<div class="dg-legend">Purple is the hybrid stack, green the memory it needs, red the all-attention baseline.</div>

## Details
- **Olmicro:** 4 GDN + 1 attention per block (up from 3:1 in Olmo Hybrid). 423B to 5.07T pretraining tokens plus 100B mid-training and 100B long-context extension. A log-linear fit on the four smaller models predicts the 2.7B score within 0.3 points. RL with no instruction tuning lifts MATH-500 from 37.4% to 77.3% in 400 steps. Caveat from Ai2 itself: at 32K, Qwen3.5, Gemma 4 and Granite 4.0 H score higher on long-context aggregates at similar or lower memory.
- **AliceAI-80B-A3B:** two context-extension stages and a reasoning/agentic stage; an auxiliary loss on MoE outputs stabilizes training at the predicted learning rate; held-out loss is shown to be a poor proxy for downstream scores. 88.7% pass@8 IMO-AnswerBench, 82.9% pass@8 LiveCodeBench v5-v6.
- **Ergo:** supports vLLM and SGLang; NVIDIA claims 10x performance at high interactivity on Vera Rubin vs GB300.
- **DR Tulu 2:** Qwen3.5-4B base, 128K context, up to 150 tool calls per rollout, no SFT. 10-benchmark average 49.3 vs Qwen3.5-397B at 50.2; simulation-trained agents average 38.2 on the live web vs 35.4 for live-trained ones.

## Relation to prior wiki
- Olmicro is the open, small-scale counterpart to Stable Gated DeltaNet-2 (11-28, which fixed linear-attention state blow-up at long context). Olmicro does not use that fix; it is the natural test bed for it.
- AliceAI joins the 11-21 to 11-27 run of hybrid linear-attention MoEs (LingSante, ERNIE 5.5 Flash) and adds a second Muon-trained data point to LoopTitan's (same day) finding that Muon changes which architecture tricks matter.

See [attention-mechanisms](attention-mechanisms.md), [kv-cache](../inference-efficiency/kv-cache.md), [scaling-laws](scaling-laws.md).
