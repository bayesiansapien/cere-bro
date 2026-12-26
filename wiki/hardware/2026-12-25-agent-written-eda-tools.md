# LLM agents beat commercial EDA tools from scratch

**TL;DR:** An agent given design files and a C++ compiler wrote its own chip layout tools and refined them using checker scores.

<div class="dg-title">The agent keeps only what the checker rewards</div>
<div class="dg-sub">The rewrite loop never needs a human to read the code.</div>

```mermaid
flowchart LR
  F["Design files<br/><small>7 RISC-V designs</small>"] --> A["Agent<br/><small>writes layout tools</small>"]
  A --> T["Tool run<br/><small>place, clock, route</small>"]
  T --> C["Checker<br/><small>five quality scores</small>"]
  C -->|rewrite| A
  C --> R["Result<br/><small>timing met 12 of 14</small>"]
  class F input
  class A core
  class T,C loop
  class R exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is the agent, amber is the build and score loop, green is the outcome.</div>

## Key findings

- Reported to beat OpenROAD and a commercial tool on all five metrics across 7 RISC-V designs at 2 process nodes.
- Met timing in 12 of 14 cases against 10.

## Gaps

Seven small designs are far from a production chip. Read from the abstract only. Seven designs are small relative to production chips.

## Relation to prior work

Follows [RSI-Kernel](2026-12-23-rsi-kernel.md) (an agent learning GPU optimization) one layer down the stack.

Concept page: [compute-economics](compute-economics.md)

Source: [link](https://arxiv.org/abs/2612.35488). Raw: `raw/twitter/feed/`
