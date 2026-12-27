# AI agents versus 1,266 ethical hackers on a sustained cyber range (2612.08464)

**TL;DR:** Over 140 runs and 4,054 hours, GPT-5.6 Sol matched high-performing human participants, faster and cheaper. Open-weight GLM-5.3 reached the average, and minimal guidance let it complete the full attack path.

<div class="dg-title">Small hints close the open-weight gap</div>
<div class="dg-sub">Same range, same 20 objectives.</div>

```mermaid
flowchart LR
  R["Cyber range<br/><small>20 linked objectives</small>"] --> S["GPT-5.6 Sol<br/><small>top human level</small>"]
  R --> G["GLM-5.3<br/><small>average human</small>"]
  G -->|little guidance| F["Full attack path<br/><small>done reliably</small>"]
  R --> D["DeepSeek-V4-Flash<br/><small>below average</small>"]
  class R input
  class S,G core
  class F exit
  class D err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the test, purple are models, green is success, red is weak.</div>

## Key findings

- 1,266 humans, 133,460 self-reported hours, is the comparison set.
- All three agents had poor operational security.
- Seven levels of informational help were tested; results depend heavily on help and on the metric.

## Relation to prior wiki

Adds to the responsible-ai cyber thread (12-24/26 reports of AI-assisted theft). Note the models tested are a generation behind the current frontier.

## Source

[arXiv 2612.08464](https://arxiv.org/abs/2612.08464). Surfaced via the X feed.
