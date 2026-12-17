# Delta-Softmax Attention (2026-12-17)

**TL;DR.** Full attention plus a key-selective erase: a thresholded cosine kernel lets a new token invalidate earlier keys it overwrites, while persistent facts get zero decay. Page-aligned kernels and Survival-Time RoPE turn the soft decay used in parallel training into physical page removal at inference. Paper: [2612.20844](https://arxiv.org/abs/2612.20844) (HF daily papers, 12-16).

<div class="dg-title">Overwritten facts leave the cache, persistent facts stay</div>
<div class="dg-sub">Training softly decays old keys. Inference turns that decay into physical page removal.</div>

```mermaid
flowchart LR
  N["New token<br/><small>may overwrite a fact</small>"] --> E["Erase kernel<br/><small>thresholded cosine</small>"]
  E -->|matching key| D["Stale entry<br/><small>decays to zero</small>"]
  E -->|no match| K["Persistent fact<br/><small>zero decay</small>"]
  D --> R["Page removal<br/><small>freed at inference</small>"]
  K --> A["Full attention<br/><small>over kept pages</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class N input
  class E loop
  class D,R err
  class A core
  class K exit
```

<div class="dg-legend">Blue is the new token, amber is the erase test, red is what leaves the cache, green is what stays.</div>

## Key findings
- Interference-free erasure capacity scales exponentially with dimension. Outdated pages are removed at zero perplexity gap in native pretraining. Solves 8x super-rank overwriting.
- Frozen models: Zero-LoRA self-distillation plus RL for Selective Erasure (RLSE) adds 0.38% parameters on Qwen3.5-9B. Beats full memory on LongBench v2 (54.87% vs 53.28% at 2048 MB). Compresses a 262K-token state 12.0x to 689 MB.
- Unlocks hybrids with 0.0 B/tok layers and doubles the asymptotic log-slope of test-time compute scaling (paper's claim).

## Relation to prior wiki
Adds a learned, key-selective alternative to heuristic eviction in [kv-cache](kv-cache.md) (compare [make-each-token-count](2026-05-12-make-each-token-count-kv-eviction.md)) and to the attention-variant list in [attention-mechanisms](../llms-foundation-models/attention-mechanisms.md). Same-day Delta N-gram follow-up (2612.24932, Looped Delta N-gram) extends the 10-31 Delta N-gram line of forward-pass memory writes.

## Research angle
Test on real agent traces. Does the clean "overwritten fact" structure occur often enough to matter?
