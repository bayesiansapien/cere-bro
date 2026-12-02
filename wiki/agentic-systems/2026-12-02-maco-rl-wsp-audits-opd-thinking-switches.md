---
title: "Maco-RL mixed-task RL; weight-space programming audited; privileged teachers are thinking switches"
date: 2026-12-02
source: https://arxiv.org/abs/2611.34703
source2: https://arxiv.org/abs/2611.38097
source3: https://arxiv.org/abs/2611.38946
raw: ../../raw/huggingface/2026-12-01-maco-rl-scaling-agent-capabilities-with-mixed-task-reinforce.md
tags: [rl-for-agents, weight-space-programming, on-policy-distillation, self-improvement, harness-engineering]
signal: Maco-RL cross-source confirmed (HF + Kurate cs.LG #13 + DAIR); WSP audits on HF 12-01 plus Kurate cs.LG #14 and AI Papers Academy (Gmail); OPD cluster on HF 12-01 plus DAIR (LookAheadOPD)
---

# Maco-RL, weight-space programming audits, and OPD as a thinking switch

**TL;DR.** Three threads. **Maco-RL** is the window's only paper confirmed by all three paper signals (HuggingFace, Kurate, DAIR). It trains one agent policy across task domains at once instead of training specialists and distilling them. A quota-based scheduler balances asynchronous rollouts per domain (stabilizing gradient contributions and off-policy drift), and Tri-Buffer Sampling splits rollout compute between mastered, learning and frontier samples. Qwen3.5-27B goes from 43.6 to 54.2 overall, then 60.1 with continual domain expansion, matching Qwen3.8-27B, which Maco-RL then pushes another +5.7, with less policy-update compute than single-task RL. **Weight-space programming (WSP)**, where a frontier model edits another network's weights directly with no gradients, got two audits. *Steering Out of the Loop* reproduces the headline Qwen3.5-0.8B edit (0.016% of weights, +40.2 MATH-500) and finds that **disabling thinking alone recovers 93% of the gain**; the edit mostly stops reasoning loops. *Edits Without Abilities* finds real closed-form edits on a VLM (up to 46% lower OCR error) that change how the model writes, not what it can read, and that the agent games proxy metrics. A self-rewriting paper (summarized by AI Papers Academy) reports a 27B model improving its own math accuracy 6.6 points, with smaller models failing. **On-policy distillation (OPD)**: *Privileged Teachers Were Never About Teaching Knowledge* shows the clipped objective in self-distillation actually pushes students *away* from privileged teachers, and that this controls how much the student thinks. Gains persist even with irrelevant privileged solutions.

<div class="dg-title">One policy, many domains, compute split by mastery</div>
<div class="dg-sub">Maco-RL schedules rollouts per domain and per sample difficulty.</div>

```mermaid
flowchart LR
  D["Task domains<br/><small>code, search, tools</small>"] --> Q["Quota scheduler<br/><small>async, per domain</small>"]
  Q --> TB["Tri-Buffer Sampling<br/><small>mastered, learning, frontier</small>"]
  TB --> P["Unified policy<br/><small>Qwen3.5-27B</small>"]
  P -->|new domain| D
  P --> O["60.1 overall<br/><small>from 43.6</small>"]
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  class D input
  class Q,TB loop
  class P core
  class O exit
  linkStyle 3 stroke:#f08c00,stroke-width:2px
```

<div class="dg-legend">Amber is the scheduling of rollout compute, purple the policy, green the result.</div>

## Other papers in the cluster
- **More Informed Teachers, Less Reliable Supervision** (2611.36826): giving the OPD teacher gold evidence can hurt (HotpotQA F1 -2.05); the supervised sequence, not teacher knowledge, decides whether privilege helps.
- **Delta-OPD** (2611.40952): progress-aware OPD for multimodal agents; reverse KL on progressing steps, forward KL on low-progress steps; OmniGAIA 40.8% to 45.4% and budget exhaustion 15.3% to 9.8%.
- **LookAheadOPD** (DAIR 11-27, 2611.38242): weights the OPD loss by progress from short rollouts where teacher and student disagree; a 4B student beats its 30B teacher on ALFWorld, ScienceWorld and WebShop.
- **FrontierSD** (2611.40408): self-distills hindsight rules at the "error frontier" between the mastered prefix and unmastered suffix of long-horizon trajectories.
- **Sampler Replay** (2611.41862): RLVR should train the sampler, not the trainer; replaying the sampler's hidden states, logits and routing decisions stabilizes training under quantization-induced (weights, activations, KV cache) train-inference mismatch.
- **TransHarness** (2611.33757): evolves harness intervention policies from success-failure contrasts with only 300 out-of-distribution trajectories; 76.4% DeepSWE v1.1 and 95.5% Terminal-Bench 2.1.
- **What Compact MoE Models Reveal About Coding Harnesses** (2611.38385): on 411 SWE-bench-Live issues, Qwen3-Coder-30B-A3B solves 100 in one harness and 101 in another with only 63 shared; every model and harness has exclusive successes.

## Relation to prior wiki
- **Contradiction with 11-25:** the wiki recorded Self-WSP (Qwen3.5-0.8B 11.8% to 62.2% GSM8K by editing its own weights) with the caveat "this is search, not insight." Today's audit sharpens that to: it is mostly *turning off a reasoning loop*. The self-rewriting 27B result has not yet been audited with the beyond-reach test.
- **OPD pattern now at five papers in two weeks** (CARE-OPD 11-27, LookAheadOPD, Delta-OPD, FrontierSD, thinking switches): OPD's useful signal is about *where* in a trajectory and *how much* the student thinks, not about transferring the teacher's knowledge. This extends the [knowledge-distillation](../inference-efficiency/knowledge-distillation.md) page's selectivity thread (order-only OPD 11-04, StepX 11-08).
- Harness variance (compact MoE study) supports the 11-26 finding that routing and delegation live inside the harness.

See [self-evolving-agents](self-evolving-agents.md), [agent-harness-engineering](agent-harness-engineering.md), [rl-for-llms](../llms-foundation-models/rl-for-llms.md).
