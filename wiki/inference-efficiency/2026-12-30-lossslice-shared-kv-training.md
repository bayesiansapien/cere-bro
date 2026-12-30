# LossSlice: read all the context, update only what learns

**Source:** HuggingFace Daily Papers · [Paper](https://arxiv.org/abs/2612.46746) · [Raw](../../raw/huggingface/2026-12-30-lossslice-decoupling-context-access-from-token-updates-in-sh.md)

**TL;DR:** In agent training only 9 to 15% of tokens carry a training signal. With shared caches, the upper layers can skip the rest. Shared-KV transformers let upper layers reuse the cache computed by lower layers. LossSlice uses that to train agents more cheaply.

<div class="dg-title">Upper layers update only graded positions</div>
<div class="dg-sub">Tool output is still readable through the lower layers' cache.</div>

```mermaid
flowchart LR
  I["Agent trajectory<br/><small>short actions, long outputs</small>"] --> Pr["Lower layers<br/><small>write KV for all</small>"]
  Pr --> K["Shared KV<br/><small>full history</small>"]
  K --> Rd["Upper layers<br/><small>update graded tokens only</small>"]
  I --> S["Planner<br/><small>traces needed positions</small>"]
  S --> Rd
  Rd --> L["Loss<br/><small>same gradients, less work</small>"]
  class I input
  class K,S loop
  class Pr,Rd core
  class L exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is data, amber is the shared cache and planner, purple is model layers, green is the result.</div>

**What is it about?**
Shared-KV transformers let upper layers reuse the cache computed by lower layers. LossSlice uses that to train agents more cheaply.

**What problem does it solve?**
Training normally recomputes every layer at every token, even for long tool outputs that are never graded.

**What's the core novelty?**
It works backward from the graded tokens to find which updates each layer truly needs, then spreads that work across GPUs. When upper layers only read context through shared KV, all gradients are preserved exactly.

**Key takeaways**
- On Gemma-4-E4B, fine-tuning is 1.47x faster on search tasks and 1.37x on coding. Online RL updates are 1.20x faster.
- On DeepSeek-V4.1-Flash, layers also pass local state to neighbors. Replaying one window removes 94% of the resulting drift and speeds 32K updates 1.54x.
- Repeating read-only layers costs only 15% per extra pass compared with full training, which makes deeper looped models cheap to train.

**Gaps in the study**
The exact version needs a shared-KV model. The DeepSeek result is approximate. Model quality over long training is not shown.

**Industrial implication**
Cache sharing started as an inference memory saving. It is now a training cost saving too, which strengthens the case for it in the next generation of open models.

**Relation to prior wiki pages**
Builds on the thread opened by LastKV (12-27, every layer reads one shared last-layer cache). Note that shared-KV designs already ship in Gemma-4-E4B and DeepSeek-V4.1-Flash, so layer sharing is further along than the 12-27 forecast assumed.
