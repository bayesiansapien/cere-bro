# Nvidia will rent, not sell, to "regional" cloud providers

[The Information](https://www.theinformation.com/articles/nvidias-big-shift-means) · [Neocloud impact](https://www.theinformation.com/articles/nvidia-shift-renting-chips-ease-neoclouds-credit-crisis) · [Raw](../../raw/rss/2026-12-11-the-information-what-nvidia-s-big-shift-means.md) · [Digest](../daily-digest/2026-12/2026-12-11.md)

**TL;DR.** In House testimony on 12-10, Jensen Huang said Nvidia will stop selling AI systems to regional cloud providers and rent them instead, keeping ownership so it can verify where GPUs are and who uses them. The aim is to curb smuggling into China.

<div class="dg-title">Ownership becomes the export control</div>
<div class="dg-sub">Nvidia keeps title, so it can check location and users.</div>

```mermaid
flowchart LR
  N["Nvidia<br/><small>keeps ownership</small>"] -->|rents| R["Regional cloud<br/><small>pays recurring fee</small>"]
  R --> U["End users<br/><small>must be disclosed</small>"]
  N --> V["Location checks<br/><small>every GPU verified</small>"]
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class N core
  class R,U loop
  class V exit
```

<div class="dg-legend">Purple is Nvidia, amber is the renting side, green is the control.</div>

## Claims
- Effective immediately for regional cloud providers (CNBC via X).
- The Information's source says it targets providers outside the US. The exact scope is not defined.
- Likely short-term revenue hit as sales become rental payments, plus recurring revenue.
- Could squeeze neocloud margins, and also relieve their borrowing problem as rates and component costs rise.
- Reaction at the hearing was mostly harsh.

## Relation to prior pages
- Follows the [BIS remote-access rule and smuggling estimate](2026-12-05-bis-remote-access-rule-gpu-smuggling.md) (over 1.5GW of restricted chips reaching China, SemiAnalysis).
- Follows 12-10: Nvidia's 10-Q disclosed a backstop for unsold neocloud capacity, and Nscale paused a site citing financing.

## Related
[compute-economics](compute-economics.md)
