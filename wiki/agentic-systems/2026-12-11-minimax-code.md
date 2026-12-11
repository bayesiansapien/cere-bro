# MiniMax Code: the same model costs up to 3x more depending on the harness

[Source](https://arxiv.org/abs/2612.13801) · [Raw](../../raw/huggingface/2026-12-10-minimax-code-harness-engineering-for-agent-efficiency.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** One checkpoint on eight coding harnesses scored about the same at the top, with token cost per task varying nearly threefold. A harness is the code around a model: tools, context handling and the loop. MiniMax measures what that code costs, then releases its own under an MIT license.

<div class="dg-title">Three scarce things: tokens, attention, reuse</div>
<div class="dg-sub">Each layer targets a different cost. Quality is held fixed by a gate.</div>

```mermaid
flowchart LR
T["Task<br/><small>same model weights</small>"] --> K["Token layer<br/><small>stable prefix, tool search</small>"]
  T --> A["Attention layer<br/><small>one coordinator agent</small>"]
  T --> L["Leverage layer<br/><small>skills, plugins, mini apps</small>"]
  K --> G["Quality gate<br/><small>no worse than baseline</small>"]
  A --> G
  L --> G
  G --> W["Accepted work<br/><small>per unit spent</small>"]
  class T input
  class K,A,L core
  class G loop
  class W exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the task, purple is the three efficiency layers, amber is the quality check, green is the output.</div>

## Key points

- 57% fewer tokens than Claude Code at matched quality, with no harness scoring higher on fewer tokens.
- Top six harnesses within 1.31 points but spending 20.7M to 48.2M tokens per task.
- Frozen prefix windows cut uncached input 95.9%. Tool search cut input 46.4% across 162 MCP tools.
- Patches for model mistakes fade as models improve. Context-cost bounds do not.

## Mechanism

Keep the prompt prefix byte-identical after tool changes, load tool definitions only on demand, run programs over tools, and compact asynchronously.

## Relation to prior pages

- Same shape as HarnessTax (12-05), where success rarely differed for a fixed model while cost differed by multiples.
- Matches the XON study (12-10): fixed rules like cache layout cut a 12-turn session 51%.

## Gaps

Vendor authors on their own model, one run per harness in places, and attention minutes are converted from text rather than timed on people.

## Related

[agent-harness-engineering](agent-harness-engineering.md)
