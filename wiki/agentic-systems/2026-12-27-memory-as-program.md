# Memory as Program: run experience instead of rereading it (2612.38570)

**TL;DR:** MemAP turns an agent's past experience into executable programs that block bad actions and score the rest, instead of pasting memories into the prompt as advice.

<div class="dg-title">Memory decides, not just suggests</div>
<div class="dg-sub">Past outcomes become rules and scores.</div>

```mermaid
flowchart LR
  T["Past traces<br/><small>actions and results</small>"] --> P["Programs<br/><small>run over traces</small>"]
  P --> G["Gate<br/><small>block bad actions</small>"]
  G --> V["Score<br/><small>value from returns</small>"]
  V --> A["Action<br/><small>then feedback</small>"]
  A -->|update state| P
  class T input
  class P core
  class G,V loop
  class A exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is memory, purple is code, amber is the check and score, green is the action.</div>

## Key findings

- WebArena success: 61.9% with GPT-4o, 68.7% with GPT-5.
- Executing the same experience beats pasting it into context. Finds precedents at twice the rate of A-MEM at the largest memory size tested.
- Evidence is mostly one benchmark family (web tasks).

## Relation to prior wiki

Extends [agent memory](agent-memory.md). Same direction as PAWL (12-25, which measures whether a saved skill actually helps before keeping it). DAIR picked it.

## Source

[arXiv 2612.38570](https://arxiv.org/abs/2612.38570) · [Code](https://github.com/MemoryAsProgram/MemAP-code). Surfaced via the X feed, 2026-12-27.
