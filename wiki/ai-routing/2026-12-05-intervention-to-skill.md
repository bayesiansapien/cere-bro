---
title: "Intervention-to-Skill: a router that needs the big model less over time"
date: 2026-12-05
source: https://arxiv.org/abs/2612.05100
tags: [routing, small-large-collaboration, agents, skills]
---

# Intervention-to-Skill: a router that needs the big model less over time

**TL;DR.** Intervention-to-Skill (I2S) turns execution-supported large-model interventions into reusable skills for a small model, with both models frozen. Against SkillGen it gains up to 27.1 score points and cuts weighted token usage by up to 63.2% on ALFWorld, WebShop and ScienceWorld.

<div class="dg-title">Escalations become training material without any training</div>
<div class="dg-sub">Both models stay frozen. Only the skill library grows.</div>

```mermaid
flowchart LR
  S["Agent step<br/><small>small model acting</small>"] --> D["Need help?<br/><small>escalation decision</small>"]
  D -->|no| E["Environment<br/><small>returns feedback</small>"]
  D -->|yes| L["Large model<br/><small>steps in once</small>"]
  L --> E
  E --> K["Skill library<br/><small>keeps verified procedures</small>"]
  K -->|reuse| S
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class S,E input
  class D loop
  class L core
  class K exit
  linkStyle 5 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is the working loop, amber is the routing choice, purple is the expensive model, green is what accumulates.</div>

> Each time the large model helps, the help is saved as a reusable skill for the small one.

**What is it about?**
A way for a small and a large language model to share an agent task cheaply.

**What problem does it solve?**
A router (the part that picks which model answers) pays for the same help again and again.

**What's the core novelty?**
It finds the exact decision where help was requested, checks it against what the environment did, and extracts the reusable procedure.

**Key takeaways**
- Tested with Qwen3-8B paired with Qwen3-32B, DeepSeek-V4-Flash or Gemini-2.5-Flash.
- Against SkillGen (a skill-generation baseline), task scores rise by up to 27.1 points.
- Weighted token use falls by up to 63.2%.
- Large-model involvement drops as skills accumulate.

**Gaps in the study**
Three simulated environments (ALFWorld, WebShop, ScienceWorld) with repetitive structure favour reuse. Skill staleness and library growth cost need study.

**Industrial implication**
Routing value can compound. A production router that logs escalations is sitting on this data already.

## Relation to prior wiki pages

- Extends routing from per-call allocation to cumulative adaptation.
- Related to Claude Code advisor mode (cheap executor consults a stronger model), noted 12-04: I2S asks what to do with each consultation afterwards.

**Links:** [Paper](https://arxiv.org/abs/2612.05100)
**Concepts:** [llm-routing](llm-routing.md)
**Raw source:** `raw/huggingface/2026-12-04-from-intervention-to-skill-evolving-small-large-language-mod.md`

*Related 2026-12-06:* [program-search economics](../agentic-systems/2026-12-06-llm-program-search-economics.md) finds the same strong-first, cheap-later shape in search chains, and [SPAR](2026-12-06-specialization-before-routing-spar.md) revisits whether MoE routers recover what experts could do.
