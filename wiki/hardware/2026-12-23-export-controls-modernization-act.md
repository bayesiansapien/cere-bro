# Export Controls Modernization Act: tools, rented GPUs and distillation

**TL;DR.** S. 6088 passed the Senate by unanimous consent and the House 331 to 0. It awaits President Trump. SemiAnalysis argues the toolmaking part could backfire by handing China the servicing know-how it lacks and by provoking rare-earth retaliation.

<div class="dg-title">Three bills in one, each closing a different route</div>
<div class="dg-sub">Tools, rented GPUs and model outputs are now separate control points.</div>

```mermaid
flowchart LR
  B["Export act<br/><small>passed, awaiting signature</small>"] --> M["MATCH<br/><small>chipmaking tools</small>"]
  B --> S["Super RASA<br/><small>remote GPU rental</small>"]
  B --> L["BLADE<br/><small>model distillation</small>"]
  M --> C["China's fabs<br/><small>343 immersion scanners</small>"]
  S --> G["Offshore clouds<br/><small>comply by Feb 17</small>"]
  L --> D["Named attackers<br/><small>public list</small>"]
  C -->|"retaliation risk"| R["Rare earths<br/><small>Beijing weighs a ban</small>"]
  class B input
  class M,S,L loop
  class C,G,D core
  class R err
  linkStyle 6 stroke:#e03131,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is the law, amber is each control, purple is who it hits, red is the feared response.</div>

## What it does
- **MATCH:** presumes denial for exports of chokepoint chipmaking tools, including every immersion DUV scanner. Servicing installed tools needs a licence, with no stated policy for granting one. Allies get 150 days to align.
- **Super RASA:** puts remote GPU access under export law. No grandfathering. Compliance date February 17.
- **BLADE:** creates a public list of distillation attackers, meaning firms that train on another lab's model outputs.

## SemiAnalysis's argument and data
- China has 343 immersion DUV scanners. Its 2026 imports so far are $7.6B in lithography and $16.3B in etch and deposition.
- A servicing ban could push that installed base to Shanghai Aishengna, which expects five domestic tools this year and up to 20 in 2027.
- BIS, the enforcing agency, got $235M of the $303M it asked for. It has 433 staff for 585 funded positions.
- More than 1.5 GW of restricted Nvidia chips still reached China.
- Nvidia leads Huawei 6.9x in units and 62.2x in total compute.

## Caveats
An opinion piece from a firm that sells related data and brokers compute. The legal reading is theirs.

## Relation to prior wiki
- Updates the 12-22 digest prediction (if signed within 30 days, offshore operators file for licences before February 17). **Still open**: no signature in this window.
- Reuters reports Beijing is weighing rare-earth curbs up to a ban, which is the retaliation SemiAnalysis warns about.
- Related: [Inner Mongolia datacenters](2026-12-21-inner-mongolia-datacenters.md) (12-21, 34 GW committed and 4 GW delivered). Concept page: [compute economics](compute-economics.md).

## Source
[SemiAnalysis](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) · [Reuters via WHTC](https://whtc.com/2026/12/23/exclusive-china-weighs-broader-rare-earth-export-curbs-in-showdown-over-us-chip-bill-sources-say/)
