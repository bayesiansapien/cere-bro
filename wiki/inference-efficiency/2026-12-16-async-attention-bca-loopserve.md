# Async Attention, BCA and LoopServe: three ways to take the KV cache off the critical path (2026-12-16)

**TL;DR.** Three papers attack the same bill from different angles. Async Attention delays when attention outputs are used so the KV cache read overlaps with later layers. Meta's BCA lets earlier cache entries absorb later context without re-encoding the prefix. LoopServe fixes the serving side of looped models, where each loop step adds KV cache and idle GPU time. A fourth paper, OpKV, shows that which KV entries to delete and which to store at low precision are different questions.

```mermaid
flowchart LR
  T["Token t<br/><small>decode step</small>"] --> L["Layers<br/><small>run without waiting</small>"]
  T --> A["Attention<br/><small>reads KV cache</small>"]
  A -->|result used later| L
  A --> K["KV store<br/><small>GPU, CPU or vector DB</small>"]
  L --> O["Next token<br/><small>no stall</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class T input
  class L core
  class A loop
  class K core
  class O exit
```

## Async Attention ([2612.13771](https://arxiv.org/abs/2612.13771))

- Idea: in decode, layers normally wait for attention to finish reading a growing KV cache. Async attention uses the attention output one or more steps later, so the read runs in parallel with later layers, is shared across adjacent tokens, or runs as sparse retrieval on CPU over an offloaded cache.
- Cost: 0.3 points of average accuracy at about 12B-parameter MoE scale with 3.5T training tokens. Prefill and sequence-parallel training are not sped up.
- Gain: attention decode latency down 1.9 to 4.9x (dense, GPU), 3.3 to 7.5x (sparse, GPU), and at least 52 to 124x (sparse, CPU), across 128K to 10M context. GPU memory stays constant.
- Gap: the model has to be trained this way, so it is not a drop-in for existing checkpoints.

## BCA: bidirectional context, append-only cache ([2612.22625](https://paperswithcode.co/paper/2612.22625))

- Meta's Bailin Wang and Chong Wang give each cached key access to the right context observed after it, using a segmental linear attention and "attention folding" so it is standard attention with a few extra dimensions. Decoding stays one forward pass per token.
- Full attention needs 15 to 26% more compute to match BCA's loss from 3e18 to 1e21 FLOPs, with better RULER up to 128K. Training step time is comparable with dedicated kernels.

## LoopServe ([2612.20507](https://arxiv.org/abs/2612.20507))

- Looped language models reuse one block several times per token. Existing servers schedule per token and lose 36 to 76% of GPU time to control, execution and memory bubbles when they batch steps exactly.
- LoopServe adds a step layer under the token layer: 77 to 90% active-kernel GPU time, 1.69x geomean capacity over fixed-depth vLLM under per-request depth, and 2.0x over loop-sglang at matched latency.

## OpKV ([2612.06975](https://arxiv.org/abs/2612.06975))

- For vision-and-language navigation agents, an entry can be costly to delete yet tolerate low-precision storage. Using attention for deletion and an attention-output reconstruction loss for precision keeps 95.67 to 101.97% of uncompressed success rate at about 18x visual-KV compression across 18,372 closed-loop episodes.

## Relation to the wiki

- **Extends** [Activation Contexts (12-14)](2026-12-14-activation-contexts.md) (move information into a frozen model's KV pairs) and [MixLoop](2026-12-11-mixloop.md) and [LoopMax (12-09)](2026-12-09-loopmax-looped-speculative-decoding.md): looped models now have a serving system.
- **N-of-a-kind:** Async Attention, BCA and Activation Contexts all change what the cache holds or when it is read, instead of shrinking it. Concept page: [KV cache](kv-cache.md).
- **Research angle:** Async Attention's staleness tolerance and BCA's right-context fold have never been combined. Does a delayed attention output hurt more when keys also change after the fact?

Sources: [HF Async Attention](../../raw/huggingface/2026-12-15-async-attention.md), [LoopServe](../../raw/huggingface/2026-12-15-loopserve-efficient-serving-of-looped-language-models-at-loo.md), [OpKV](../../raw/huggingface/2026-12-15-how-far-can-we-compress-on-the-limits-of-kv-caching-for-visi.md).
