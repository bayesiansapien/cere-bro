---
title: "Amazon Ergo on Vera Rubin NVL72: how a 1.1T agentic model is served"
date: 2026-12-09
topic: inference-efficiency
source: NVIDIA Developer blog (AI lab watcher)
raw: ../../raw/labs/2026-12-09-111630-labs.md
---

# Amazon Ergo on Vera Rubin NVL72: how a 1.1T agentic model is served

**TL;DR.** NVIDIA published the serving write-up for Amazon Ergo, the open-weight model Amazon released on 12-02 ([release entry](../llms-foundation-models/2026-12-02-olmicro-aliceai-ergo-open-releases.md)). Ergo is a 1.1T-parameter mixture-of-experts (MoE) model with 55B active parameters and a 1M-token context, built for long coding-agent sessions. NVIDIA reports up to 89,500 tokens per second per GPU on Vera Rubin NVL72 (6.5M system-wide) against 58,500 on GB300 NVL72. At a high per-user token rate, it claims up to 10x throughput per GPU and about 6x tokens per dollar. All figures are NVIDIA's own, measured on SemiAnalysis AgentX coding-agent traces with tuned SGLang configs.

<div class="dg-title">Ergo cuts memory in the model, then NVIDIA cuts waiting in the serving stack</div>
<div class="dg-sub">Three savings stack: a small KV cache by design, fewer GPU launches, and reused context across turns.</div>

```mermaid
flowchart LR
  M["Ergo model<br/><small>1.1T MoE, 55B active</small>"] --> A["Hybrid attention<br/><small>3 of 4 layers windowed</small>"]
  M --> S["Sparse experts<br/><small>8 of 256 per token</small>"]
  A --> K["Small KV cache<br/><small>16 global layers only</small>"]
  K --> H["Tiered cache<br/><small>GPU and host memory</small>"]
  S --> F["Fused kernels<br/><small>MegaMoE over NVLink</small>"]
  H --> R["KV-aware routing<br/><small>Dynamo sends to warm worker</small>"]
  F --> O["Tokens per dollar<br/><small>up to 6x vs GB300</small>"]
  R --> O
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class M input
  class A,S,K,H,F core
  class R loop
  class O exit
```

<div class="dg-legend">Blue is the model, purple is a saving mechanism, amber is the routing decision, green is the result.</div>

## What the model does to keep the KV cache small
- **64 layers, three of every four use sliding-window attention over the last 512 tokens.** Only the 16 global layers keep a full-context KV cache, so cache memory grows slowly as a session nears 1M tokens.
- **Sparse experts.** After one dense layer, each token goes to 8 of 256 experts plus one shared expert, so about 5% of parameters are active.
- **Speculative decoding.** A ~3B draft model (Ergo DSpark) proposes blocks of tokens that the main model verifies together.

## What NVIDIA, RadixArk and SGLang added
- **Token generation:** overlapped draft and verification, fused kernels, CUDA graphs (fewer repeated GPU launches).
- **Expert communication:** at high concurrency, MegaMoE fuses token dispatch, expert compute and output combine into one kernel over NVLink.
- **Long context reuse:** prompt processing is spread across GPUs to cut time to first token. Hierarchical KV caching keeps reusable context in GPU and host memory. Prompt-encoding caching avoids re-tokenizing unchanged history.
- **Fleet level:** Dynamo does KV-aware routing (send a request to the worker that already holds its context) and disaggregated serving (prefill and decode scale separately).

## How this relates to the wiki
- **Extends [KV cache](kv-cache.md).** A second architecture for the same problem MiniMax M4 attacked on 12-08 ([MSA2 + MFlashKV](2026-12-08-msa2-mflashkv-ssd-kv-cache.md)). MiniMax made the cache 4x smaller per token and moved it to SSD. Ergo bounds the cache by making most layers local, then tiers it between GPU and host memory. Two routes to the same end, and neither paper compares against the other.
- **Confirms [speculative decoding](speculative-decoding.md) as default.** A 3B drafter ships with the flagship. Today's [LoopMax](2026-12-09-loopmax-looped-speculative-decoding.md) is the same idea applied to looped models.
- **Hardware.** The 10x claim is at "high per-user token rate", the regime where NVLink bandwidth and fused kernels matter. It is not a claim about every operating point. See [compute economics](../hardware/compute-economics.md).

**Research angle.** The 6x tokens-per-dollar figure uses assumed hourly GPU costs and one workload. Open question: how much comes from Rubin hardware versus the software stack (MegaMoE, hierarchical cache)? Running the same stack on GB300 with all optimizations would separate them.
