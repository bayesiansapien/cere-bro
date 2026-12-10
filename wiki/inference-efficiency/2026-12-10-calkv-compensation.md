# What learned KV cache compensation actually repairs

**TL;DR.** Give the repair network the statistics of the wrong document and it keeps 82% to 92% of its benefit.

**Source:** [Paper](https://arxiv.org/abs/2612.11620) · [raw](../../raw/huggingface/2026-12-08-what-learned-kv-cache-compensation-actually-repairs.md)

<div class="dg-title">The repair is mostly a constant correction</div>
<div class="dg-sub">Dropped tokens are summarized, but their content explains only a small part of the gain.</div>

```mermaid
flowchart LR
  H["Past tokens<br/><small>full KV cache</small>"] --> S["Selector<br/><small>keeps a fraction</small>"]
  S -->|keep| K["Kept KV<br/><small>used as normal</small>"]
  S -->|drop| M["Mean key and value<br/><small>summary of evicted</small>"]
  M --> C["CalKV<br/><small>two small networks</small>"]
  C -->|mostly fixed shift| A["Attention<br/><small>kept plus correction</small>"]
  K --> A
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class H input
  class C,A core
  class S loop
  class K exit
  class M err
```

<div class="dg-legend">Blue is input, amber is the keep-or-drop choice, green is kept, red is evicted, purple is the repair.</div>

## Relation to prior wiki

Explains what compensation methods recover, which prior work had not isolated. See [KV cache](kv-cache.md).

**What is it about?**
The KV cache is the stored attention state for earlier tokens. Compression methods keep some of it, drop the rest, and often add a small stand-in for what was dropped.

**What problem does it solve?**
It was unclear what a learned stand-in recovers. If it recovers content, richer summaries should help more.

**What's the core novelty?**
A control experiment. Swap in another document's statistics, or give the network no statistics at all, and compare.

**Key takeaways**
- Learned compensation works only if all compressed layers are calibrated together. Fitted layer by layer it gains nothing.
- A same-size adapter that sees no statistics matches it. A state storing 65x more does no better.
- On Qwen3-8B it improves RazorAttention and CAKE (two eviction methods) by 1.2 to 1.8 points on RULER, a long-context test.
- The document's own statistics add a small but real part.

**Gaps in the study**
Models run from 0.6B to 14B. The 1.2 to 1.8 point gain is modest, and frontier MoE models with windowed attention are untested.

**Industrial implication**
Compression stacks can add a cheap fixed calibration without storing anything extra per request.

**Research angle.** If the loss is mostly a shift, better compensation will not come from richer summaries. It comes from better selection. That fits their finding that KVzip, the strongest eviction selector they tested, still gains from it. It also suggests testing whether the same shift appears in models with built-in local attention such as Amazon's Ergo (the 1.1T model where three of four layers see only 512 tokens, covered 12-09).
