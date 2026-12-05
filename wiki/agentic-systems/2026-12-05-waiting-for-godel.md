---
title: "Waiting for Gödel: better at the task, not better at improving"
date: 2026-12-05
source: https://arxiv.org/abs/2612.06167
tags: [self-improving-agents, evaluation, harness]
---

# Waiting for Gödel: better at the task, not better at improving

**TL;DR.** The authors separate the editor from the target in self-improving agents. Self-modification of harnesses raised validation scores across five models and three benchmarks, but evolved editors did not consistently make better edits, though they used fewer tokens.

<div class="dg-title">Test the editor, not the score</div>
<div class="dg-sub">Old and new agents get the same patient to improve.</div>

```mermaid
flowchart LR
  I["Initial agent<br/><small>starting harness</small>"] --> S["Self-modify<br/><small>rewrites own harness</small>"]
  S --> E["Evolved agent<br/><small>higher task scores</small>"]
  I --> J["Same targets<br/><small>both edit them</small>"]
  E --> J
  J --> N["Edit quality<br/><small>no consistent gain</small>"]
  J --> C["Edit cost<br/><small>fewer tokens</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class I input
  class S,E core
  class J loop
  class C exit
  class N err
  linkStyle 5 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is the start, purple is self-change, amber is the controlled comparison, red is the missing gain, green is the saving.</div>

> Agents that rewrote their own harness scored higher. They did not become better rewriters.

**What is it about?**
A test for recursive self-improvement, where each upgrade should make the next upgrade easier.

**What problem does it solve?**
Rising benchmark scores cannot show whether the ability to improve has itself improved.

**What's the core novelty?**
It splits two roles. One agent edits and another is edited. The original and the self-modified agent then compete as editors.

**Key takeaways**
- Self-modification raised validation scores across all five models and three benchmarks.
- Evolved editors did not consistently edit better, even when selection favoured it.
- They used fewer tokens per edit.
- A simple prompt change to the baseline closed much of the advantage prior work reported.

**Gaps in the study**
Only harness edits are tested, not weights or training pipelines. Short improvement chains could hide slow compounding.

**Industrial implication**
Ask any self-improving agent claim for this controlled editor comparison. Microsoft's [Sico-GUI](https://huggingface.co/microsoft/Sico-GUI-9B), a family of phone-control models released today, is the contrast: seven rounds of self-collected data raised Android task success from 45.4% to 61.5%, which is real task gain but not evidence the improver improved.

## Relation to prior wiki pages

- Direct check on the self-evolving-agent results accumulated on the concept page: task gains are not improver gains.
- Contrast with Microsoft Sico-GUI (task success 45.4% to 61.5% over seven self-collected rounds).

**Links:** [Paper](https://arxiv.org/abs/2612.06167) · [DAIR thread](https://x.com/dair_ai/status/2128859426593587306)
**Concepts:** [self-evolving-agents](self-evolving-agents.md)
**Raw source:** `raw/kurate/2026-12-05-cs-ai.md and the arXiv abstract`
