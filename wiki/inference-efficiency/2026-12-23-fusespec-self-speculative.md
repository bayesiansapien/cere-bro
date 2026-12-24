# FuseSpec: verify and draft in the same forward pass (2612.37709)

**TL;DR.** Speculative decoding (guess several tokens cheaply, then check them with the big model) normally alternates between a drafter and the target. FuseSpec makes the frozen target draft for itself through a LoRA adapter that is active only on the drafting rows. One pass checks the current guess and writes the next.

<div class="dg-title">One forward pass checks the last guess and writes the next one</div>
<div class="dg-sub">There is no separate drafter waiting its turn.</div>

```mermaid
flowchart LR
  C["Context<br/><small>accepted tokens so far</small>"] --> F["Shared pass<br/><small>one frozen target model</small>"]
  P["Current draft<br/><small>tokens awaiting a check</small>"] --> F
  F --> V["Verify rows<br/><small>plain target weights</small>"]
  F --> L["Draft rows<br/><small>LoRA switched on</small>"]
  V -->|"accepted"| O["Output<br/><small>exact target tokens</small>"]
  L --> U["Micro-verifier<br/><small>guesses likely accepted prefixes</small>"]
  U -->|"next draft"| P
  class C,P input
  class F,V,L core
  class U loop
  class O exit
  linkStyle 4 stroke:#2f9e44,stroke-width:2px
  linkStyle 6 stroke:#f08c00,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the single target model doing two jobs, amber is the step that limits wasted drafts, green is output.</div>

## Mechanism
- **Row-gated LoRA.** Verification rows use the untouched target weights, so output stays exact. Drafting rows use the adapter.
- **Micro-verifier.** The next draft must start before the current one is checked. A small module reuses draft features to guess the few most likely accepted prefixes, so drafting positions grow as O(MB) rather than O(B²).

## Results (SPEED-Bench throughput split, FP8, one GB200, one request at a time, greedy decoding, reasoning mode off)

| Target | DSpark avg tok/s | FuseSpec avg tok/s | FuseSpec vs plain decoding |
|---|---|---|---|
| Qwen3-8B | 836 | 1,159 | 3.63x |
| Qwen3-14B | 541 | 818 | 3.48x |
| Qwen3.8-27B | 367 | 476 | 3.12x |
| Gemma4-26B-A4B | 590 | 880 | 2.90x |

- The gain over DSpark depends on context. It is roughly 10 to 28% at 1K tokens and 46 to 80% at 16K.
- 14 to 43% more accepted tokens per target pass than the strongest baseline for each target.

## Gaps
Batch serving is untested. At concurrency one the bottleneck is memory bandwidth, which is where sharing a pass helps most. Edge hardware is also untested.

## Relation to prior wiki
- **Same direction as** [LoopMax](2026-12-09-loopmax-looped-speculative-decoding.md) (12-09, a looped model drafts with its own weights and cache) and [OmegaLoop](../llms-foundation-models/2026-12-22-omegaloop-deep-looping.md) (12-22, shallow loops verify drafts). All three remove the separate drafter. FuseSpec is the one that works on an ordinary, non-looped model.
- **May ease** [drafter drift](2026-12-20-dflash2-drafter-realignment.md) (12-20, a base drafter gave only +15% on a fine-tuned model). The adapter would still need retraining after a fine-tune, and the paper does not test this.
- Concept page: [speculative decoding](speculative-decoding.md).

## Research angle
Test concurrency 8 to 64. Extra drafting rows are nearly free when bandwidth is the limit, and stop being free when compute is.

## Source
[arXiv 2612.37709](https://arxiv.org/abs/2612.37709) · found through the X Following feed ([post](https://x.com/rS_alonewolf/status/2135668439968776385)), not in the HuggingFace list
