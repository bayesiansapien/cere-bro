# Reasoning effort under a comment cap (code review)

**TL;DR:** Salesforce capped AI reviewers at two comments per pull request. High reasoning effort then raised cost per matched bug for all five models tested, 1.19x to 2.57x. Only GPT-6.2 Sol clearly found more.

<div class="dg-title">With a comment cap, extra thinking mostly adds cost</div>
<div class="dg-sub">Choose model and effort together, and price the useful finding.</div>

```mermaid
flowchart LR
  P["Pull request<br/><small>code diff</small>"] --> R["Pick model+effort<br/><small>the routing choice</small>"]
  R -->|low| L["One cheap pass<br/><small>lowest cost per bug</small>"]
  R -->|high| H["Long reasoning<br/><small>1.2x to 2.6x dearer</small>"]
  L --> C["Two comments<br/><small>what gets read</small>"]
  H --> C
  class P input
  class R loop
  class L exit
  class H err
  class C core
  linkStyle 1 stroke:#2f9e44,stroke-width:2px
  linkStyle 2 stroke:#e03131,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the choice, green is cheaper per bug, red is dearer.</div>

## Claims
- Seven models, 150 benchmark PRs plus 160 historical and 20 new open-source PRs.
- Without a cap, high effort looked better, but the gain vanished at matched comment counts.
- At low effort Claude Haiku 5.5 matched 68 bugs, near Sonnet 5.5's 73 and above GPT-6.2 Sol, at a twelfth of Sol's cost per match.
- Two low-effort Haiku passes (up to four comments) matched 96 bugs for $0.48; one Sonnet pass matched 73 for $3.04.

## Caveats
One human rater (the author), small confirmed-bug counts, and one judge model shares a vendor with a tested model.

## Relation to prior pages
Extends [LLM routing](llm-routing.md): effort level is a second routing axis beside model choice.

**Source:** [arXiv 2612.25690](https://arxiv.org/abs/2612.25690) (via X)
