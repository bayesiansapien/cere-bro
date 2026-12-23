# Disaggregated serving of a hybrid MoE on Ironwood TPU (Google Developers + RadixArk)

**TL;DR.** Google and RadixArk served GLM-5.3-Flash (320B total, 18B active; 45 layers: 34 linear-attention KDA, 11 sparse DSA, 42 FP8 MoE, plus a multi-token-prediction head) on Ironwood TPU with SGLang-TorchTPU. Splitting prefill and decode onto separate chips reached 45,481 tok/s/chip at 71.6 p90 interactivity (1P2D, 12 chips), +15% to +62% per chip over colocated TP8/EP1, at identical accuracy. Workload: 1M-context agentic coding, about 97% theoretical prefix-cache hit rate, real speculative decoding.

<div class="dg-title">Prefill and decode want different topologies</div>
<div class="dg-sub">Pipeline parallelism wins prefill, tensor plus decode-context parallelism wins decode.</div>

```mermaid
flowchart LR
  R["Request<br/><small>1M-context agent turn</small>"] --> P["Prefill pool<br/><small>PP8, async P2P hand-off</small>"]
  P -->|"KV hand-off"| D["Decode pool<br/><small>TP8/EP1 + 8-way DCP</small>"]
  D --> T["Tokens<br/><small>45K tok/s/chip</small>"]
  P -.-> X["Cache-split tax<br/><small>about 20% past one host</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class R input
  class P,D core
  class T exit
  class X err
```

<div class="dg-legend">Blue is the request, purple is a serving pool, green is output, red is the unsolved scaling cost.</div>

## Findings
- **Fused MoE ring kernel:** a 4-slot VMEM DMA ring prefetches three FP8 experts from HBM while one computes, 1.8 to 2.0x over gmm_v2 at EP1.
- **Bounded page-table gather:** at a 1M limit a cycle-level cost model picks the unroll depth, 4.3x faster on short contexts than scanning all 64 chunks.
- **Eager-op storm:** every request arrival or completion injected a 15.7 to 20.4 ms TPU idle bubble (about 60% of decode idle time). Removing it cut TTFT 38%.
- **P/D ratio rule:** capacity matching, 1P ceiling divided by 1D throughput.
- **Open cost:** scaling past one prefill host on 1M-context agentic workloads pays about a 20% cache-split tax that routing alone does not close.

## Wiki links
Extends [KV cache](../inference-efficiency/kv-cache.md) (the cache-split tax is the multi-host version of the prefix-reuse problem in [Prefix-Cache Thrashing](../inference-efficiency/2026-12-19-prefix-cache-thrashing.md)) and [memory hierarchy](memory-hierarchy.md) (VMEM is the on-chip scratchpad the kernel is budgeted around). Vendor-reported numbers.

Source: [Google Developers Blog](https://developers.googleblog.com/disaggregated-serving-for-hybrid-moe-models-scaling-glm-53-flash-on-ironwood-tpu-with-sglang-torchtpu/) · raw: `raw/labs/2026-12-23-120217-labs.md`
