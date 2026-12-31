# MnemBound: real fragments, a fake event

**TL;DR:** With access control working, an agent can still stitch two customers' records into one event that never happened.

**Source:** HuggingFace Daily Papers  
**Links:** [Paper](https://arxiv.org/abs/2612.46914)

<div class="dg-title">Keep events inside one tenant</div>
<div class="dg-sub">Permission on each fragment does not protect the composed story.</div>

```mermaid
flowchart LR
  A["Tenant A record<br/><small>real and allowed</small>"] --> I["Shared index<br/><small>mixes both</small>"]
  B["Tenant B record<br/><small>real and allowed</small>"] --> I
  I --> G["Agent recall<br/><small>joins fragments</small>"]
  G --> X["False event<br/><small>99.1% when mixed</small>"]
  A --> F["Bounded retrieval<br/><small>one tenant at a time</small>"]
  F --> O["Clean recall<br/><small>0 of 2,400 crossed</small>"]
  class A,B input
  class I,F loop
  class G core
  class O exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is stored data, amber is retrieval, purple is the model, green is safe, red is the failure.</div>

## What it is
A benchmark for agent memory shared by several customers (tenants).

## Problem
Systems check who may read each fragment and where it came from. Neither check says whether the fragments belong to the same event.

## Core novelty
It names the failure "fragment-faithful, event-false recall" and measures it by changing only how evidence is retrieved.

## Key takeaways
- Retrieval that respects tenant boundaries gives 0 of 2,400 crossed recalls. Mixed retrieval gives 2,378 of 2,400.
- Careful prompting and separate blocks per tenant barely help.
- A checker needs one extra signal: whether the fragments share a boundary. It need not reveal which tenant.
- Even bounded retrieval mixed events inside one tenant in 604 of 2,302 recalls.

## Gaps
Synthetic security-team data, simplified retrieval and two models of 24B to 30B. The 99.1% is the rate once mixed evidence reaches the context, not how often that happens in deployed systems.

## Implication
Memory vendors need boundary metadata at retrieval time. Prompt instructions are not an isolation control.

## Relation to prior wiki pages
Adds a composition failure to the agent memory page, next to the 12-21 finding that self-improving agents miss silent changes.

**Raw source:** [2026-12-30-mnembound-fragment-faithful-event-false-recall-in-multi-tena.md](../../raw/huggingface/2026-12-30-mnembound-fragment-faithful-event-false-recall-in-multi-tena.md)
