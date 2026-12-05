---
title: "Export controls reach remote GPU access"
date: 2026-12-05
source: https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things
tags: [semiconductor, export-controls, compute-economics, nvidia]
---

# Export controls reach remote GPU access

**TL;DR.** SemiAnalysis argues from trade statistics that restricted NVIDIA GPUs have reached China at scale (over 1.5GW by its data) and explains the 19 November BIS Interim Final Rule, which treats large remote access as export, adds five countries to licensing, tightens foundry and OSAT shipments, and rescinds the AI Diffusion rule. Existing remote access needs a license or cutoff by 2027-02-17.

<div class="dg-title">The new rule closes three routes at once</div>
<div class="dg-sub">Renting, re-shipping and offshore tape-out all now need permission.</div>

```mermaid
flowchart LR
  N["BIS interim rule<br/><small>issued November 19</small>"] --> A["Remote access<br/><small>counts as export</small>"]
  N --> C["Five countries<br/><small>need chip licenses</small>"]
  N --> T["Tape-out route<br/><small>foundries need licenses</small>"]
  A --> D["Deals delayed<br/><small>over 12.58B dollars tracked</small>"]
  C --> D
  T --> D
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
  class N input
  class A,C,T loop
  class D err
```

<div class="dg-legend">Blue is the rule, amber is each closed route, red is the commercial cost.</div>

> China records 75 times more server value arriving from Taiwan than Taiwan says it ships there.

**What is it about?**
A SemiAnalysis report on GPU smuggling evidence and the new US rules.

**What problem does it solve?**
Restricted chips reached China through third countries, and Chinese firms could rent them remotely.

**What's the core novelty?**
The Bureau of Industry and Security (BIS) now treats remote access to about 200 or more GB300 chips as an export. It adds Indonesia, Malaysia, Singapore, Thailand and Brazil to the license list. Foundries and packagers need licenses unless the chip designer is on an approved list of 33.

**Key takeaways**
- SemiAnalysis says its data shows over 1.5GW of restricted NVIDIA chips ended up in China.
- Trade data alone suggests at least about $11B of value in 2026.
- Existing remote access needs a license or a cutoff by 2027-02-17.
- It estimates under 10% of world compute (FLOPs) is shipped to China, countering Huang's claim of conceding 40% to 60% of the world.

**Gaps in the study**
The trade codes include ordinary servers, and the AI-chip share is inferred from unit prices. The 1.5GW and deal figures come from SemiAnalysis's own paid models.

**Industrial implication**
SemiAnalysis expects Chinese labs to train at home and serve abroad, partly by licensing weights to US inference hosts for a 20% to 30% royalty. NVIDIA the same day delayed its quarterly filing a second time, citing material weaknesses in internal controls ([The Information](https://www.theinformation.com/briefings/nvidia-delays-quarterly-filing-citing-material-weaknesses-internal-controls)).

## Relation to prior wiki pages

- Extends the compute-economics thread on capacity under stress: [12-04](2026-12-04-trainium4-trellis-4bit-trn3sr.md) recorded resale of over-committed compute.
- Single-source estimates from SemiAnalysis's paid models; treat magnitudes as claims.

**Links:** [Article](https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things)
**Concepts:** [compute-economics](compute-economics.md)
**Raw source:** `raw/rss/2026-12-04-semianalysis-no-red-flags-jensen-is-back-but-things-have-changed.md`
