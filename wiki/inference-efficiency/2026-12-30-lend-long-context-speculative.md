# LEND: the small drafter borrows the big model's eyes

**Source:** HuggingFace Daily Papers · [Paper](https://arxiv.org/abs/2612.45079) · [Code](https://github.com/TUDa-HWAI/LEND) · [Raw](../../raw/huggingface/2026-12-29-lend-ultra-long-context-speculative-decoding-needs-only-one.md)

**TL;DR:** A drafter trained on 4,000 tokens works at 1 million tokens by borrowing one group of the target model's attention heads. Speculative decoding speeds up generation: a small drafter guesses several tokens and the large target model checks them in one pass. LEND makes this work on very long inputs.

<div class="dg-title">Learn near, borrow far</div>
<div class="dg-sub">The drafter attends to the last 128 tokens and reads the rest through copied heads.</div>

```mermaid
flowchart LR
  C["Long input<br/><small>up to 1M tokens</small>"] --> T["Target model<br/><small>already read it</small>"]
  T --> K["Target KV cache<br/><small>stored once</small>"]
  K --> R["Borrowed reader<br/><small>frozen head copies</small>"]
  N["Recent tokens<br/><small>small fixed window</small>"] --> D["Drafter<br/><small>guesses a block</small>"]
  R --> D
  D -->|draft| T
  T --> O["Accepted tokens<br/><small>about 5 per step</small>"]
  class C,N input
  class K,R loop
  class T,D core
  class O exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is text, amber is the borrowed memory path, purple is a model, green is the result.</div>

**What is it about?**
Speculative decoding speeds up generation: a small drafter guesses several tokens and the large target model checks them in one pass. LEND makes this work on very long inputs.

**What problem does it solve?**
Drafters trained on short text guess badly on long input. Training them on long text is expensive, and their own cache grows with the input.

**What's the core novelty?**
While writing an answer, one group of the target's attention heads mostly looks at the sentence that holds the answer. LEND copies that group, freezes it and lets it read the target's existing cache. The drafter's own attention covers only the last 128 tokens.

**Key takeaways**
- On 20 long-input sets (32K to 1M tokens) with Qwen3.5-4B it accepts 4.91 tokens per step. The DSpark drafter gets 1.87, and 3.73 even with long-context training.
- Decoding runs 3.28x as fast as the target alone. DSpark manages 1.20x.
- The drafter cache stays at 2.5 MiB whatever the input length.

**Gaps in the study**
Targets are only 4B to 15B with thinking turned off. Prefill is unchanged: at 1M input and 4,096 output tokens the whole request is only 1.42x faster. Each target needs its own reader heads picked.

**Industrial implication**
Long-context agent serving can get fast drafting without a long-context training run. Larger targets and reasoning mode are the tests that matter next.

**Relation to prior wiki pages**
Follows FuseSpec (12-23, the frozen target drafts for itself through a small adapter) and Red Hat's GLM-5.4 drafter (12-25). All three get drafting knowledge from the target and not from a bigger drafter.
