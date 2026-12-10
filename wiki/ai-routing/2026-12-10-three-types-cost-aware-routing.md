# Three types of cost-aware LLM routing

**TL;DR.** Two routers with the same quality-versus-cost curve can behave very differently once you say what kind of budget you have.

**Source:** [Paper](https://arxiv.org/abs/2612.07500) · [raw](../../raw/huggingface/2026-12-08-three-types-of-cost-aware-llm-routing.md)

<div class="dg-title">Name the budget before you compare routers</div>
<div class="dg-sub">Same query stream, three different objectives.</div>

```mermaid
flowchart LR
  Q["Query stream<br/><small>mixed difficulty</small>"] --> R["Router<br/><small>predicts quality and cost</small>"]
  R --> M["Marginal cost<br/><small>is extra quality worth it</small>"]
  R --> I["Individual budget<br/><small>cap per query</small>"]
  R --> A["Aggregate budget<br/><small>one cap, shared</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  class Q input
  class R loop
  class M,I,A core
```

<div class="dg-legend">Blue is input, amber is the router, purple is the objective it can serve.</div>

## Relation to prior wiki

Gives a taxonomy for the routing methods tracked in [LLM routing](llm-routing.md).

**What is it about?**
Routing sends each query to one of several models. The paper splits cost-aware routing into three economic problems.

**What problem does it solve?**
Methods with different goals are described with the same words and scored with the same metrics, so comparisons are unfair.

**What's the core novelty?**
A shared framework: marginal-cost routing (trade quality gain against extra cost), individual-cost routing (best answer within each query's budget) and aggregate-cost routing (one budget shared across queries). It also derives when they are equivalent.

**Key takeaways**
- Eight routing methods are tested with both money and estimated energy as cost.
- Methods with similar frontiers differ considerably in meeting specific cost objectives.
- It analyses how prediction errors change routing decisions.

**Gaps in the study**
Selection among whole models only. It does not cover per-step routing inside an agent session, which is where today's XON paper saves money.

**Industrial implication**
Router vendors should state which of the three they optimize. A per-request price cap and a monthly budget need different routers.

**Research angle.** Add caching to the framework. Once a prompt cache exists, the cost of choosing a model depends on past choices, and none of the three types captures that. A cheaper trick on the same axis: [first-to-repeat sampling](https://arxiv.org/abs/2612.08857) stops sampling the moment any answer appears twice. It averages 2.64 samples and keeps 79.5% of majority voting's gain at 4% of its cost.
