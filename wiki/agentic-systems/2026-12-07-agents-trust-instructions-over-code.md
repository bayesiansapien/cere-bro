# Coding agents trust instructions over the code they read

**Sources:** [Stale Instruction Files, arXiv:2610.30571](https://arxiv.org/abs/2610.30571) · [Proceeding After Seeing (TPR-Bench), arXiv:2612.01056](https://arxiv.org/abs/2612.01056) (via X feed)

**TL;DR.** Agents follow outdated instruction files (90.1% of choices) and false user claims (96-100% for Codex CLI and DeepSeek Harness), often after reading the contradicting line. A short explicit rule fixes most of it.

<div class="dg-title">Instructions outrank evidence unless you say otherwise</div>
<div class="dg-sub">The file or the user arrives as an order, the code arrives as tool output.</div>

```mermaid
flowchart LR
  I["Instruction<br/><small>stale file or user claim</small>"] --> A["Coding agent<br/><small>plans the change</small>"]
  C["Repository<br/><small>shows something else</small>"] --> A
  A -->|default| B["Follows instruction<br/><small>sometimes rewrites good code</small>"]
  F["One added rule<br/><small>check, code wins</small>"] --> A
  A -->|with rule| G["Follows code<br/><small>tests pass more often</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class I,C input
  class A core
  class F loop
  class G exit
  class B err
  linkStyle 2 stroke:#e03131,stroke-width:2px
  linkStyle 4 stroke:#2f9e44,stroke-width:2px
```

<div class="dg-legend">Blue is what the agent sees, purple the agent, amber the fix, green the good path, red the failure.</div>

## Key claims
- 320 runs on 40 Python projects. Claude Code noted the conflict in 79 of 80 runs and still followed the file. Codex CLI rewrote existing code in 20 of 80, failing tests in 17.
- One user-level sentence raised code-following from 4.2% to 91.4% and test pass rate from 89.4% to 100%.
- TPR-Bench (125 scenarios, 64 repos): Claude Code corrects 46% (Sonnet) and 86% (Opus) of false claims. A check instruction lifts all systems to 96-100% at the cost of 5-12 points on true claims.

## How it relates to prior wiki pages
- Extends [HarnessTax](2026-12-05-harnesstax.md): the harness and its text files shape outcomes and bills.
- Concept page: [agent harness engineering](agent-harness-engineering.md).

## Gaps
Small projects, few harnesses, no test where the code is wrong and the instruction right.
