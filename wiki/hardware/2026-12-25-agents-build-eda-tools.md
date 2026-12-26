# Agents that write their own chip design tools

**Date:** 2026-12-25 · **Source:** [MetaEDA-Bench](https://arxiv.org/abs/2612.35130), [LLM agents vs commercial EDA](https://arxiv.org/abs/2612.35488) · **Raw:** `raw/huggingface/2026-12-25-metaeda-bench-can-ai-agents-build-the-tools-that-design-chip.md`

**TL;DR.** Two papers have agents write placement, routing and related tools for specific circuits, then judge the result with a separate checker.

<div class="dg-title">The agent writes the tool, then the tool makes the chip</div>
<div class="dg-sub">A separate checker, not the agent, judges the layout.</div>

```mermaid
flowchart LR
  S["Specification<br/><small>circuit intent</small>"] --> A["Agent<br/><small>writes EDA code</small>"]
  A --> L["Layout<br/><small>placement and routing</small>"]
  L --> C["Checker<br/><small>scores, violations</small>"]
  C -->|feedback| A
  C --> O["Accepted layout<br/><small>passes rules</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class S input
  class A core
  class L core
  class C loop
  class O exit
```

<div class="dg-legend">Blue is input, purple is building, amber is the check, green is the result.</div>

## Key claims

- MetaEDA-Bench: tools from GPT-6.3 Astra produced accepted layouts for 15 circuits, DeepSeek-V4.1-Flash for 7.
- On five circuits with paired commercial results, commercial tools used less area starting from GPT's netlist than from its RTL.
- A Huawei co-authored paper reports beating OpenROAD and a commercial tool on five metrics across 7 RISC-V designs (reported via an X summary).
- Gap: small open circuits, not production chips.

## Relation to prior work

A semiconductor data point alongside [RSI-Kernel](2026-12-23-rsi-kernel.md) (agents writing GPU kernels).

## Links

[GPU kernels](gpu-kernels.md)
