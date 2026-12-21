# China's West Texas: 34GW committed, about 4GW delivered

**TL;DR:** China has plenty of power there. Getting it to the racks is the problem. A field visit to Inner Mongolia's two datacenter hubs, Ulanqab and Horinger, plus the firm's model of 1,000+ Chinese facilities.

<div class="dg-title">Power exists, the wires to campuses do not yet</div>
<div class="dg-sub">Inner Mongolia has signed far more datacenter load than it has built or connected.</div>

```mermaid
flowchart LR
  E["Coal, wind, solar<br/><small>surplus exported today</small>"] --> W["Grid build<br/><small>7.6GW planned lines</small>"]
  W --> C["Committed<br/><small>about 34GW</small>"]
  C --> D["Delivered<br/><small>about 4GW</small>"]
  C --> U["Under build<br/><small>about 4GW</small>"]
  C --> L["Not started<br/><small>about 26GW</small>"]
  class E input
  class W loop
  class C core
  class D,U exit
  class L err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is energy, amber is the bottleneck, purple is paper capacity, green is real, red is not yet started.</div>

## Source
[Report](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) · SemiAnalysis (newsletter essay)
Raw capture: `raw/gmail/2026-12-21-newsletters.md` (local)

## Problem
Public capacity figures were far too low (12.5GW for Ulanqab alone in June), and the market assumed China has no power limit.

## Approach
A bottom-up count of about 34GW committed, split into delivered, building and planned, with a separate look at whether the grid can reach the campuses.

## Findings
- About 4GW delivered, 4GW under construction and 7GW with a dated plan. The rest is at the land or power-quota stage.
- Power costs about $0.055/kWh all-in, roughly half the price in China's biggest cities.
- Rack use stayed above 65% and Ulanqab became a net power importer in 2025.
- Domestic systems are landing there, including a 10,000-card Ascend 950DT cluster at Horinger.

## Limits
The free part gives headline numbers only. The constraint analysis is paywalled. A commitment is a letter of intent, not a building.

## Why it matters
Chinese inference supply can grow a lot by 2028 (the firm expects live capacity to triple from 2026). Watch 2027, which it expects to be tight on grid connection.

## Relation to prior pages
Follows the chip-supply thread in [compute economics](compute-economics.md). The 12-20 valuation note saw chip shares fall while earnings forecasts rose.
