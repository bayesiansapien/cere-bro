---
title: "SubQ Savant: a 4M-token sparse-attention model at $0.10/$0.50 per million tokens"
date: 2026-12-03
source: https://subq.ai
raw: X Following-feed captures 2026-12-02 evening / 2026-12-03 morning (gitignored)
tags: [sparse-attention, long-context, pricing, kv-cache]
---

# SubQ Savant: long context priced like a small model

**TL;DR.** Subquadratic launched SubQ Savant (API model `subq-savant-1.4`), built on its own sparse attention mechanism that reads only part of the context per token. The company reports **256x less attention compute than a Transformer at 4M tokens** (via @omarsar0; no paper captured). Vendor numbers: 4M-token context, **$0.10 in / $0.50 out / $0.01 cached input per million tokens with no long-context premium** (about 20x cheaper than Sonnet 5.5 at $2.00/$10.00), 386 output tok/s, time to first token under 45 s at 4M tokens, **RULER 92.6% at 4M** (13 tasks), AA-LCR 84.5 (Sonnet 5.5 82.2, GPT-6 Luna 84.2), LongBench V2 68, GPQA Diamond 92.4 (Sonnet 95.6), DeepSWE 66.4 (Sonnet 71.0, Luna 66.6), Fin-RATE 52.2 (Sonnet 64.8). A sibling product, SubQ Snap, is a long-context decision model. The pitch: agents keep their full history of decisions and tool calls instead of summarizing or evicting it.

<div class="dg-title">Pay for the context you read, not the context you hold</div>
<div class="dg-sub">Sparse attention makes per-token cost nearly flat in context length, so the price premium disappears.</div>

```mermaid
flowchart LR
  C["4M-token context<br/><small>repo, logs, filings</small>"] --> S["Sparse selector<br/><small>picks what each token reads</small>"]
  S --> A["Attention on subset<br/><small>256x less compute</small>"]
  A --> O["Answer<br/><small>$0.50 per M out</small>"]
  C -.->|dense baseline| D["Full attention<br/><small>quadratic cost, premium</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class C input
  class S loop
  class A core
  class O exit
  class D err
```

<div class="dg-legend">Blue is the context, amber is the selection step, purple is the reduced attention, green is the output, red is the dense alternative.</div>

## What to trust and what not
- All benchmarks are vendor-reported; RULER at 4M has no competitor numbers because nobody else reports at that length.
- Agentic coding and finance agent tasks still trail Sonnet 5.5 by 5-13 points, so this is a context workhorse, not a frontier replacement.
- The mechanism is undisclosed. Whether it is query-dependent block selection (MoBA/DSA style) or something else determines whether the KV cache itself still grows linearly. A 4M-token dense KV cache is enormous; if they hold it, serving cost lives in memory, not FLOPs.

## Relation to prior wiki pages
- **Sparse attention keeps moving from paper to product:** LightningMoBA (11-21, per-query block thresholds, 1.20-1.60x end to end, [summary](../inference-efficiency/2026-11-21-lightningmoba-dynamic-block-attention.md)), RiRoPE (12-02, renumber selected keys to short distances so sparse attention improves long context, see the 12-02 digest), ERNIE 5.5 Flash's DSA layers (11-24). Savant is the first standalone API whose price sheet is built on it.
- **Contradicts the "compact everything" default** of the harness pages (11-26 RECAP learned compaction, 11-27 model-driven compaction): if 4M context is $0.10/M, keeping raw history (Hatchery's argument the same day) becomes cheaper than engineering summaries.
- **Complements prompt caching economics** (11-22, cached input 20x cheaper on a 652K-token repo, [summary](../inference-efficiency/2026-11-22-qwen4-max-whole-repo-prompt-caching.md)): Savant prices cached input at $0.01/M.
- Concept pages: [attention-mechanisms](attention-mechanisms.md), [kv-cache](../inference-efficiency/kv-cache.md).

Sources: [subq.ai](https://subq.ai) · [launch thread](https://x.com/alex_whedon/status/2128158992551587996) · [@omarsar0 on 256x](https://x.com/omarsar0/status/2128165991280791628)
