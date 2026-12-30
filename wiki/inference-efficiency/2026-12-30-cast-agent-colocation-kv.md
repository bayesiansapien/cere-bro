# Cast: where each agent runs decides your cache hits

**Source:** HuggingFace Daily Papers · [Paper](https://arxiv.org/abs/2612.46239) · [Raw](../../raw/huggingface/2026-12-30-cast-locality-aware-co-location-for-efficient-multi-agent-ll.md)

**TL;DR:** Sending a request back to the machine that holds its cache is not enough. Which other agents share that machine decides whether the cache survives. In a multi-agent system the same agents are called again and again, each with a growing context. The KV cache (saved attention memory of past tokens) can be reused if the next call lands where the old one ran. Cast decides which agents to place together.

<div class="dg-title">Group agents so their caches survive</div>
<div class="dg-sub">The new part is a cost model that picks who shares a serving instance.</div>

```mermaid
flowchart LR
  P["Agent profiles<br/><small>call rate, context growth</small>"] --> M["Cost model<br/><small>predicts hits and speed</small>"]
  M --> R["Router<br/><small>places agent groups</small>"]
  R --> S["Serving instances<br/><small>each holds KV</small>"]
  S --> H["Cache hit<br/><small>skip the prefill</small>"]
  S -->|evicted| X["Miss<br/><small>recompute, stalls neighbors</small>"]
  S -->|drift| M
  class P input
  class M,R loop
  class S core
  class H exit
  class X err
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, amber is the placement decision, purple is the server, green is a saved prefill, red is wasted work.</div>

**What is it about?**
In a multi-agent system the same agents are called again and again, each with a growing context. The KV cache (saved attention memory of past tokens) can be reused if the next call lands where the old one ran. Cast decides which agents to place together.

**What problem does it solve?**
Cache-affinity routing keeps an agent on one server. It ignores that neighbors compete for the same cache memory and push each other out. A miss also forces a prefill (reading the prompt again) that slows everyone else's decoding.

**What's the core novelty?**
A cost model predicts, for any proposed group, how much cache survives, how much prefill is missed and how long each shared step takes. On mixture-of-experts models (where each token uses only a few specialist sub-networks) it also counts agents that share experts. A runtime moves agents as load changes.

**Key takeaways**
- Across four agent workflows, mean call latency falls up to 44% and job completion time up to 42% against the Agentix scheduler.
- For reuse gaps longer than 128 seconds, Agentix hits only 8% of reusable tokens. Cast keeps 62%.
- Placement changes both how much work there is and how fast each step runs.

**Gaps in the study**
Tests run on 2 to 4 workstation GPUs, not a large cluster. The authors say the gain shrinks once the system is saturated. The headline numbers are best cases.

**Industrial implication**
Agent serving is a routing problem with memory in it. Expect serving frameworks to add group placement next to prefix-aware routing within a year.

**Relation to prior wiki pages**
Extends the cache-as-state-with-a-price framing on the KV cache concept page. TurboReflect (12-22, reuses a whole generate-critique loop as one program) reduces the work inside one agent. Cast decides where many agents sit.
