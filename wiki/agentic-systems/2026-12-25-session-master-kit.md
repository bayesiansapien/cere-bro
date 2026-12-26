# Session Master Kit: running a long-lived coding loop across sessions

**TL;DR:** An open-source kit keeps one planning session and many workers going across context limits, with an append-only ledger for decisions.

<div class="dg-title">Keep decisions on disk so sessions can be thrown away</div>
<div class="dg-sub">A ledger and a handover note replace a long context window.</div>

```mermaid
flowchart LR
  U["Human<br/><small>decides</small>"] --> M["Master session<br/><small>plans and reviews</small>"]
  M --> W["Workers<br/><small>implement changes</small>"]
  W --> R["Reviewer<br/><small>separate agent</small>"]
  M <--> L["Ledger<br/><small>append-only memory</small>"]
  R --> M
  class U input
  class M,W,R core
  class L exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the person, purple is agents, green is durable state.</div>

## Key findings

- Average main-session context per request fell from about 380k to 185k tokens between two periods.
- Its index returned 19% less text for docs and 61% less for code than the agents' own search.
- 1,409 of 1,498 ledger tasks done across four projects.

## Gaps

One developer, before-and-after comparison, no control.

## Relation to prior work

A practitioner counterpart to the harness-engineering cluster.

Concept page: [agent-harness-engineering](agent-harness-engineering.md)

Source: [link](https://arxiv.org/abs/2612.39690). Raw: `raw/huggingface/2026-12-24-session-master-kit-running-a-long-lived-autonomous-loop.md`
