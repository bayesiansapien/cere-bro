# AuthorityKV: KV compression can change who the model obeys

[Source](https://arxiv.org/abs/2612.14376) · [Raw](../../raw/huggingface/2026-12-10-authoritykv-preventing-authority-reversals-in-kv-cache-compr.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** Three common compressors flipped 2,055 of 7,200 decisions so the model followed a tool or user message over the system prompt. KV compression drops the stored state of tokens that a scorer judges old or unimportant. AuthorityKV adds one rule on top: protected text is kept first, and untrusted tool or retrieved text is dropped first.

<div class="dg-title">Rank by who may give orders first, then by usefulness</div>
<div class="dg-sub">The scorer and the memory budget stay the same. Only the order of eviction changes.</div>

```mermaid
flowchart LR
P["Prompt spans<br/><small>system, user, tool text</small>"] --> A["Authority tiers<br/><small>protected, eligible, demoted</small>"]
  A --> S["Usual scorer<br/><small>ranks inside each tier</small>"]
  S --> C["Compressed cache<br/><small>same size as before</small>"]
  C --> O["Model answer<br/><small>follows the rules</small>"]
  A -.->|demoted| E["Evicted first<br/><small>injected instructions</small>"]
  class P input
  class A loop
  class S core
  class C,O exit
  class E err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the new ordering rule, purple is the old scorer, green is the result, red is what goes first.</div>

## Key points

- Roles and provenance alone remove 91% of the observed reversals.
- Adding a sentence-level injection detector removes 97%. Annotated span boundaries remove all.
- The same rule raises system-prompt compliance on System-IFEval and stops injected instructions on LongBench while keeping the answer.
- Results hold on a 14B model.

## Mechanism

A training-free tiering layer that plugs into any score-based compressor at the same budget, using the chat roles and source labels an orchestrator already has.

## Relation to prior pages

- New failure mode for the compression line: LLMLingua-style and score-based eviction were judged on task accuracy only.
- Extends the 12-07 stale-instructions result, where agents obeyed instruction files over evidence and an explicit precedence rule fixed most cases.

## Gaps

The conflict benchmark is controlled, with short answers and explicit conflicts. No multi-step agent runs, and no batched or quantized serving stack.

## Related

[kv-cache](kv-cache.md)
