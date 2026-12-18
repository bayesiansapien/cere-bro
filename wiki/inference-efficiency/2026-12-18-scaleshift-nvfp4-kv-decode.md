# ScaleShift: faster decode attention on NVFP4 KV caches (Blackwell)

**TL;DR.** Storing the KV cache (saved attention keys and values) in 4-bit NVFP4 cuts HBM traffic on B200 GPUs. Once it is that small, decode attention is no longer purely memory-bound. ScaleShift removes the two compute bottlenecks that appear: dequantizing every key and value through registers, and softmax's running-max rescaling across warps. Result: up to 1.50x faster decode attention than the trtllm-gen kernel at up to 93% of peak memory bandwidth. In vLLM on three models, decoding steps are up to 1.23x faster and end-to-end throughput is 1.15x higher on a decode-heavy workload, with comparable accuracy. Source: [paper](https://arxiv.org/abs/2612.20134) via an X thread (details secondhand). Raw: `raw/twitter/feed/2026-12-17-*-ranked.json`.

<div class="dg-title">Quantizing the cache moves the bottleneck from memory to compute</div>
<div class="dg-sub">ScaleShift attacks the two new compute costs, not the memory read.</div>

```mermaid
flowchart LR
  K["NVFP4 KV<br/><small>4-bit keys and values</small>"] --> D["Old path<br/><small>dequantize via registers</small>"]
  D --> S["Softmax<br/><small>running max, rescaling</small>"]
  K --> M["Mixed-precision MMA<br/><small>raw FP4 straight in</small>"]
  M --> F["Fixed max<br/><small>power-of-two scale</small>"]
  F --> O["Output<br/><small>up to 1.5x faster</small>"]
  S --> O2["Output<br/><small>baseline speed</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class K input
  class D,S err
  class M,F core
  class O,O2 exit
```

<div class="dg-legend">Blue is the cache, red is the old costly path, purple is ScaleShift, green is the output.</div>

## How it works

- Block scales are applied to per-block partial results and to attention probabilities, not to individual elements, so raw FP4 values go straight into the matrix units.
- A fixed maximum plus a power-of-two scale replaces the running maximum, which removes cross-warp reductions and repeated rescaling and avoids overflow.

## Relation to the wiki

Extends [kv-cache](kv-cache.md) and [quantization](quantization.md). It is the kernel-side counterpart to the 12-17 Delta-Softmax Attention result (erase stale entries) and 12-17 looped-model cache sharing: three different levers on the same HBM bill.

## Research angle

Does the fixed-max trick hold on long-context workloads with heavy outliers? The accuracy claim covers reasoning and long-context benchmarks only at the tested models.
