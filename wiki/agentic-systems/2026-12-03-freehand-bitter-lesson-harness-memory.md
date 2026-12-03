---
title: "Freehand and the bitter lesson for harnesses and memory (plus Self-Context, ReAPO)"
date: 2026-12-03
source: https://arxiv.org/abs/2612.02442
raw: ../../raw/huggingface/2026-12-02-freehand-the-bitter-lesson-comes-to-agent-harnesses.md
tags: [agent-harness, agent-memory, context-management, cost]
---

# Freehand: the bitter lesson comes to agent harnesses

**TL;DR.** Microsoft Research's Freehand (2612.02442, HF #1 with 148 upvotes, Kurate cs.AI #8 at ai_rating 7.5, amplified by DAIR and AI Weekly: cross-source confirmed) is a general-purpose harness built on one rule: give the model a shell, its own editable memory/history, and a meter (tokens, cost, time), then let it decide everything else. The instructions are about 200 words. Across five domains and three frontier families it beats each model's first-party harness (Codex, Claude Code, Gemini CLI) in **all 11 settings, by 5.1 points on average at 49% lower cost**, and runs fastest; in a controlled rerun the others take 17-62% longer. It also beats OpenCode, Pi, DeepSeek Harness and a bash-only harness that still fixes its workflow and timeouts. **With lower-tier models the first-party harnesses win again.** Conclusion: "As models grow stronger, the best harness is the one that decides the least."

The same day, two other pieces made the same argument for neighbouring layers:
- **Hatchery, "The bitter lesson for agent memory"** (essay + experiments): an agent running SQL and search over its own immutable event log matches or beats specialised memory systems on all major memory benchmarks, scales with model intelligence, and "dreaming" (offline consolidation) adds nothing over raw logs on strong models. Memory stores compress at write time and lose what a future query needs; search over the log defers compression to query time.
- **ReAPO (UiPath, NeurIPS 2026):** a plain ReAct agent that reads traces, edits prompts and keeps or reverts each change matches or beats GEPA-style evolutionary prompt search with 2-7x fewer evaluation runs ($17.4 vs $64.5).
- **Self-Context (2612.01681)** is the structured counterpoint: a graph-based plug-in that lets the model manage its own context (an editable working graph of attempts and findings, plus fold/unfold of history into notes that can be restored). It also hands control to the model, but through a designed interface.

<div class="dg-title">The harness shrinks to three things; the model decides the rest</div>
<div class="dg-sub">Everything a mainstream harness presets (workflow, timeouts, compaction) moves to the model.</div>

```mermaid
flowchart LR
  T["Task<br/><small>any domain</small>"] --> M["Frontier model<br/><small>chooses workflow</small>"]
  S["Shell<br/><small>one general tool</small>"] --> M
  H["Own history<br/><small>model edits and compacts</small>"] --> M
  K["Meter<br/><small>tokens, cost, time</small>"] --> M
  M --> R["Result<br/><small>+5.1 pts, -49% cost</small>"]
  M -.->|weak model| P["Presets help<br/><small>first-party wins</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class T input
  class S,H,K loop
  class M core
  class R exit
  class P err
  linkStyle 4 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is the task, amber is the three things the harness still provides, purple is the model, green is the outcome, red is the boundary where presets still win.</div>

## Relation to prior wiki pages
- **N-of-a-kind (pattern now well past three):** NVIDIA's model-driven context management (11-27, giving the model a context API nearly tripled GPT 6.1 at a 32K budget, [summary](2026-11-27-model-driven-context-management.md)); AGL-SKILL (11-28, an unguided coding agent with a metric beat published skill optimizers, and two gains came from *removing* the model's scaffolding, [summary](2026-11-28-equal-budget-ladder-and-harness-optimizers.md)); and now Freehand, Hatchery and ReAPO in one day. The field has converged: once the model is strong, hand it the scissors.
- **Boundary condition matters:** Freehand's own weaker-model reversal matches the 11-27 finding that compaction timing varies widely by model. Read together, harness design is a function of model tier, which is a routing problem: the same router that picks the model should pick how much harness to wrap around it.
- **Tension with the Memory Trap** (Princeton + Anthropic, 2611.07554, circulated the same day): compressed memories generalize to the wrong scope and make agents skip checks on later high-stakes tasks. Hatchery's raw-log approach keeps scope context that summaries drop; whether raw-log search avoids the trap is untested.
- **Cost angle:** the 49% saving comes mostly from not paying for preset tool suites and fixed compaction. It complements the 11-22 "harness sets the bill" thread ([summary](2026-11-22-claude-code-code-mode-and-agent-token-cost.md)).
- Concept pages: [agent-harness-engineering](agent-harness-engineering.md), [agent-memory](agent-memory.md).

**Open question.** Freehand's "meter" is a cost signal visible to the model. Does showing the model its own spend change behaviour on its own (budget-awareness), and is that the real source of the 49%?

Sources: [Freehand 2612.02442](https://arxiv.org/abs/2612.02442) · [code](https://github.com/microsoft/FreeHand) · [Hatchery essay](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · [Self-Context 2612.01681](https://arxiv.org/abs/2612.01681) · raw: [Freehand](../../raw/huggingface/2026-12-02-freehand-the-bitter-lesson-comes-to-agent-harnesses.md), [Self-Context](../../raw/huggingface/2026-12-02-self-context-graph-based-context-self-management-for-long-ho.md), X feed captures 2026-12-02/03 (gitignored)
