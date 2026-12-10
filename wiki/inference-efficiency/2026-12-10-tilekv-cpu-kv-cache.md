# TileKV: a KV cache built for CPU serving

**TL;DR.** On a CPU, reusing a cached prefix can be slower than recomputing it, so shrinking the cache is the wrong target. Read time is.

**Source:** [Paper](https://arxiv.org/abs/2612.12029) · [Thread](https://x.com/YuvrajInfer/status/2130644397645840654) · [raw](../../raw/twitter/feed/2026-12-10-morning-ranked.json)

<div class="dg-title">Read the cached prefix fewer times, and in a format the chip can use directly</div>
<div class="dg-sub">All three changes cut seconds spent reading memory.</div>

```mermaid
flowchart LR
  R["Hit request<br/><small>reuses a prefix</small>"] --> S["Shared reads<br/><small>attention heads share loads</small>"]
  S --> Q["INT8 KV<br/><small>no conversion on read</small>"]
  Q --> X["Matrix engine<br/><small>Intel AMX multiplies</small>"]
  X --> P["Step scheduler<br/><small>predicts read time</small>"]
  P --> O["Goodput<br/><small>up to 48.3x vLLM</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class R input
  class S,Q,X core
  class P loop
  class O exit
```

<div class="dg-legend">Blue is the request, purple is the cache design, amber is scheduling, green is the result.</div>

## Relation to prior wiki

Extends KV compression to CPU serving, where read time and not size binds. See [KV cache](kv-cache.md).

**What is it about?**
TileKV (Yonsei University) is a new KV cache for prefix caching (reusing the cache for shared prompt openings) on CPUs with matrix units.

**What problem does it solve?**
CPUs read cached data far more slowly than GPUs. Standard kernels read a cached prefix many times, and many quantized formats need converting on every read.

**What's the core novelty?**
Share each read across the computation, store the cache as 8-bit integers the matrix engine accepts directly, and schedule steps by predicted read time.

**Key takeaways**
- Up to 48.3x goodput (requests served within the latency target) over vLLM, implemented inside vLLM.
- The thread reports a 28-core Xeon with a 100 ms per-token target, with 48.3x on Qwen3-8B and 8.8x on a 30B MoE.

**Gaps in the study**
The headline is a best case on one hardware setup. A large multiple over a CPU baseline can mean the baseline was far from tuned.

**Industrial implication**
CPU-only serving becomes plausible for long, prefix-heavy workloads, at a time Railway (a cloud provider) reports CPU quotes rising 20% to 30% before orders confirm.

**Research angle.** The same read-bandwidth framing applies to host-memory KV tiers behind GPUs. Check whether TileKV's read-time predictor improves GPU schedulers too.
