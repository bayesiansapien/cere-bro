# SpeedCUA: a small model acts while a big one supervises

**Source:** HuggingFace Daily Papers and Kurate (cross-source confirmed, HF + Kurate) · [Paper](https://arxiv.org/abs/2612.41976) · [Raw](../../raw/huggingface/2026-12-29-real-time-computer-use-agents-with-asymmetric-self-play.md)

**TL;DR:** A 4B model clicks, a 27B model advises without blocking. The pair is faster and slightly better than the 27B alone. A computer-use agent operates a screen by clicking and typing. SpeedCUA splits the job between a fast small executor and a stronger supervisor.

<div class="dg-title">The expensive model advises, it does not block</div>
<div class="dg-sub">Both models are trained together, one frozen while the other learns.</div>

```mermaid
flowchart LR
  S["Screen<br/><small>changing environment</small>"] --> E["Executor 4B<br/><small>clicks and codes</small>"]
  S --> V["Supervisor 27B<br/><small>plans and reviews</small>"]
  V -->|async hints| E
  V -->|hard case| T["Takeover<br/><small>supervisor acts</small>"]
  E --> D["Done<br/><small>2.14x faster</small>"]
  T --> D
  D -->|reward success and speed| E
  class S input
  class E,V core
  class T loop
  class D exit
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is input, purple is a model, amber is escalation, green is the finished task.</div>

**What is it about?**
A computer-use agent operates a screen by clicking and typing. SpeedCUA splits the job between a fast small executor and a stronger supervisor.

**What problem does it solve?**
Big models plan well but are slow while the screen keeps changing. Small models are fast but recover badly from errors. Usual pairings make the small one wait.

**What's the core novelty?**
Guidance arrives asynchronously, so the executor keeps acting. Self-play reinforcement learning updates each model with the other frozen, on a shared reward for success and fewer steps.

**Key takeaways**
- OSWorld-Verified: 65.6% in 146.2 seconds per task, against 62.6% and 2.14x the time for the 27B alone.
- OSWorld 2.0: 26.5% with a 1.67x speedup.
- On Realtime-Bench, where the world moves while the model thinks, it completes 35.0% with no extra training.

**Gaps in the study**
The absolute scores on the hardest sets remain low. The abstract does not report GPU cost, and running two models at once uses more hardware.

**Industrial implication**
This is routing trained end to end instead of hand-written rules. Executor-plus-supervisor is likely to become a standard shape for latency-bound agents.

**Relation to prior wiki pages**
Extends WorkX (12-23, routes each turn between a local and a cloud model) and SAND (12-22, a small model decides when to think). Here the two models learn the handoff.
