# Level of Detail Attention: blur old context instead of deleting it

**Date:** 2026-12-08
**Links:** [Paper](https://arxiv.org/abs/2612.06330) · [Code](https://github.com/featherless-ai/LoD-paper)

## TL;DR

Instead of skipping less important tokens, the method keeps a summary of each group of them in the attention calculation. A way to make attention cheaper on a model you already have, with no retraining. Similar past entries are grouped. Important groups are read token by token. The rest contribute one average each. Sparse attention attends to a few tokens and ignores the others. A wrong guess loses information completely, and the remaining weights get distorted.

<div class="dg-title">Every old token still counts, some only as a summary</div>
<div class="dg-sub">Only the regions that matter for this query are opened in full.</div>

```mermaid
flowchart LR
  K["KV history<br/><small>grouped by similarity</small>"] --> R["Router<br/><small>scores each region</small>"]
  Q["Query<br/><small>current token</small>"] --> R
  R -->|important| O["Open region<br/><small>every token exact</small>"]
  R -->|minor| S["Closed region<br/><small>one summary entry</small>"]
  O --> A["One softmax<br/><small>mixes both together</small>"]
  S --> A
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class K,Q input
  class R loop
  class O,S core
  class A exit
```

<div class="dg-legend">Blue is input, amber the routing choice, purple the two resolutions, green the result.</div>

**What's the core novelty?**
Resolution replaces the keep-or-drop choice. The same grouping also lets the cache be stored as 4-bit offsets from each group's average.

**Key takeaways**
- Attention alone runs 4x to over 13x faster at 128K tokens on Qwen3.8-27B.
- End to end, our reading of the paper's plots is about 2x per decode step at batch 8 and far less at batch 1. At 8K there is little to gain.
- Cache memory falls from 8.0 to 3.4 GiB per request at 128K, a 57% cut.
- Text perplexity stays within 0.26% of full attention. On RULER, a long-context recall test, Qwen drops from 96.17 to 94.39.

**Gaps in the study**
Losses concentrate in multi-needle retrieval and question answering. Continuous batching and other hardware are untested. The second model tested, K2-Horizon-32B, gains less and uses more cache at 8K.

**Industrial implication**
This is a candidate option for long-context serving of open models today. MiniMax's approach above needs a new model. This one needs new kernels.

## Relation to prior wiki

- Complements [AutoCache](2026-12-04-autocache-agentic-prefix-cache-compression.md) (12-04, agent-searched prefix cache compression).
- Unlike [MSA2](2026-12-08-msa2-mflashkv-ssd-kv-cache.md) it needs no retraining.
- Concept page: [KV cache](kv-cache.md).

## Raw source

- [2026-12-07-level-of-detail-attention-allocating-resolution-instead-of-s.md](../../raw/huggingface/2026-12-07-level-of-detail-attention-allocating-resolution-instead-of-s.md)
