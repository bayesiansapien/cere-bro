# Where the Tokens Go

**TL;DR.** The model picks few of the tokens you pay for. The harness picks most of them, and four kinds of harness bug were silently billing the same context twice.

**Source:** [Paper](https://arxiv.org/abs/2612.11850) · [DAIR note](https://academy.dair.ai/papers/where-the-tokens-go-decision-models-and-harness-optimizations-in-a-production-co-2612.11850) · [raw](../../raw/twitter/feed/2026-12-10-morning-ranked.json)

<div class="dg-title">Two levers on the bill: fixed rules and small decisions</div>
<div class="dg-sub">The big model is untouched. Everything that changes cost sits around it.</div>

```mermaid
flowchart LR
  T["Session turn<br/><small>prompt plus tool output</small>"] --> O["Fixed rules<br/><small>cache layout, output digests</small>"]
  T --> D["Decision model<br/><small>tools, effort, model</small>"]
  O --> L["Chosen LLM<br/><small>Opus or Sonnet</small>"]
  D --> L
  L --> B["Bill<br/><small>per token, every call</small>"]
  B -.->|defects| R["Re-billed context<br/><small>paid for twice</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class T input
  class L core
  class D loop
  class O,B exit
  class R err
```

<div class="dg-legend">Blue is the turn, amber is the small decision model, purple is the big model, green is rules and the bill, red is waste.</div>

## Relation to prior wiki

Confirms HarnessTax ([12-05](2026-12-05-harnesstax.md): the wrapper moves cost more than success). Adds a decision-model router as a lever. See [agent harness engineering](agent-harness-engineering.md) and [LLM routing](../ai-routing/llm-routing.md).

**What is it about?**
XON measured what its production terminal coding agent, puq code, does to token cost. The data is 504 test-graded multi-turn sessions, single-turn runs and comparisons with five other agents.

**What problem does it solve?**
Coding agents are billed per token. Little was published about where a shipping agent's tokens actually go.

**What's the core novelty?**
It separates two levers. Optimizations are fixed rules, such as how the prompt cache is laid out. Decisions are made by a small decision model (a cheap model that returns a choice, not prose) that picks tools, search results, effort level and which LLM to call.

**Key takeaways**
- Optimizations cut a twelve-turn session by 51% on Claude Opus 5.5 and 28% on Sonnet 5.5, with model and effort fixed.
- Lowering effort from high to medium cut cost 17% to 40%. All decisions together cost under 0.1% of a session.
- With its router choosing Sonnet, puq code finished a new benchmark for 65% less than Claude Code on Opus, passing every test.
- Gains of 40% to 61% on single-turn tasks fell to noise over full sessions. Several per-call savings raised total cost.

**Gaps in the study**
A vendor measured its own product. At equal model settings it cost about the same as Claude Code or slightly less, so the 65% is mostly the model swap. The three-vendor comparison uses small samples.

**Industrial implication**
Measure whole sessions, not calls. This backs two earlier findings: HarnessTax (12-05, the study showing the wrapper program changes cost far more than success rate, now also on HuggingFace) and Anthropic's [harness playbook](https://claude.dev/blog/unhobbling-agent-harnesses) of 12-08, which found a reviewer on every tool call raised cost about 89% with no accuracy gain.

**Research angle.** Nobody reports how a router's savings interact with prompt caching. Switching models mid-session throws away the cache, so the right unit may be the session, not the step. MiniMax's open-sourced [coding harness](https://x.com/MiniMax_Code/status/2130495399840661856) with a technical report on token economics is a second public testbed.
