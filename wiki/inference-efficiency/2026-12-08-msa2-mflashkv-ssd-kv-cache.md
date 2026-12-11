# MiniMax Sparse Attention 2 and MFlashKV: the KV cache moves to SSD

**Date:** 2026-12-08
**Links:** [MSA2 paper](https://arxiv.org/abs/2612.07395) · [MFlashKV repo and paper](https://github.com/MiniMax-AI/MFlashKV) · [MiniMax post](https://x.com/MiniMax_AI/status/2129781908368441380)

## TL;DR

Serving from SSD kept 99.3% of the speed of GPU memory while the cache still fit, then pulled far ahead once it did not. The KV cache is the stored attention state a model rereads for every new token. It grows with context and normally lives in HBM (the GPU's fast, scarce memory). MiniMax's new model, M4, keeps most of it on SSD instead. Long agent sessions pile up huge histories, including paused ones. The authors say retained state can reach tens of terabytes, while a server holds at most 4 TB of ordinary RAM. RAM also costs about 22x more than SSD per gigabyte.

<div class="dg-title">Choose the blocks early, and the slow read hides behind compute</div>
<div class="dg-sub">The selection made two layers ahead is the real one, not a guess to be corrected.</div>

```mermaid
flowchart LR
  H["Layer n-2<br/><small>earlier hidden state</small>"] --> I["Indexer<br/><small>picks top blocks</small>"]
  I --> S["SSD pool<br/><small>full KV history</small>"]
  I --> C["HBM cache<br/><small>hot blocks, shared</small>"]
  S -->|4 KB reads| C
  H --> W["Layers between<br/><small>GPU keeps computing</small>"]
  C --> A["Layer n attention<br/><small>blocks already there</small>"]
  W --> A
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class S input
  class H,W,A core
  class I loop
  class C exit
```

<div class="dg-legend">Purple is GPU compute, amber the block choice, blue storage, green the fast cache.</div>

**What's the core novelty?**
The model is trained so each layer chooses its context blocks using the hidden state from two layers earlier. That gives time to fetch them while the GPU works. Keys and values share one vector, so 16 tokens fill exactly one 4 KB SSD page. A related fix: this page covered [M4's launch](../daily-digest/2026-12/2026-12-06.md) on 12-06, when the SSD claim had no systems paper behind it.

**Key takeaways**
- The new attention design (MSA2) stores 4x less cache per token per layer than M3, MiniMax's previous model.
- In FP8 (8-bit numbers), its kernels reach 4.48x the attention throughput (useful TFLOP/s) of the previous design on prompt reading and 8x on generation, each design measured with its own head layout.
- At a 25 ms per-token latency target, SSD serving delivered 53.8K tokens per second against 38.8K for keeping everything in HBM, which is the 39% figure.
- At equal batch size it reaches 95.1% to 97.5% of all-HBM throughput. The win is capacity, not faster steps.

**Gaps in the study**
All numbers are the vendor's, replayed on its own cluster of 32 NVMe drives across four nodes. The trick needs a model trained with lookahead, so it does not drop into existing open models. The MSA2 paper also notes that index compression is sensitive to where a single needed token sits.

**Industrial implication**
Serving cost for long agent sessions may shift from "buy more HBM" to "train the model for the storage you can afford". It needs Hopper or newer GPUs with a supporting network card, or Huawei's Ascend 950. One post relaying the M4 blog claims 3x the throughput of Kimi K3.1 on an NVIDIA GB300, using an Ascend chip with half the HBM. Treat that as unverified.

## Update 2026-12-11: the systems paper

[MFlashKV paper](https://arxiv.org/abs/2612.09588) ([raw](../../raw/huggingface/2026-12-10-mflashkv-llm-model-and-storage-infrastructure-co-design-for.md)). On MiniMax-M4 (3T-parameter class) it keeps accuracy and HBM-level throughput with KV on SSD. Against Janus, a speculative prefetcher, it reports 1.5x to 1.8x output throughput and 48% to 52% lower latency per output token. Abstract only; vendor-measured.

## Relation to prior wiki

- Extends [the 12-06 coverage of MiniMax M4's technical report](../daily-digest/2026-12/2026-12-06.md) (12-06), which claimed SSD-backed KV without a systems paper behind it.
- Sharpens the question in [Inference Routing](../ai-routing/2026-12-07-inference-routing-systems-survey.md) (12-07, cache-aware routing): if cache lives in a shared SSD pool, which GPU holds it matters less.
- Concept pages: [KV cache](kv-cache.md), [memory hierarchy](../hardware/memory-hierarchy.md).

## Raw source

- [2026-12-07-minimax-sparse-attention-2-hardware-efficient-long-context-m.md](../../raw/huggingface/2026-12-07-minimax-sparse-attention-2-hardware-efficient-long-context-m.md)
