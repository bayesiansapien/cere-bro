# REINFORCE-K: stable asynchronous RL with a KL penalty

**TL;DR:** In asynchronous RL the engine generating rollouts and the learner disagree on token probabilities, from older weights and different numerical kernels. NVIDIA keeps unclipped importance sampling and adds one KL penalty toward the engine's recorded probabilities.

<div class="dg-title">One extra penalty tolerates a stale, different rollout engine</div>
<div class="dg-sub">The learner keeps the exact update and is pulled gently toward what the engine recorded.</div>

```mermaid
flowchart LR
  E["Rollout engine<br/><small>old weights, other kernels</small>"] --> T["Tokens + probs<br/><small>what the engine saw</small>"]
  T --> IS["Unclipped ratio<br/><small>reweights each token</small>"]
  T --> KL["KL penalty<br/><small>keeps learner close</small>"]
  IS --> U["Learner update<br/><small>stable training</small>"]
  KL --> U
  U -->|syncs later| E
  class E,T input
  class IS core
  class KL loop
  class U exit
  linkStyle 2,5 stroke:#f08c00,stroke-width:2px
  classDef input fill:#d0ebff,stroke:#1971c2,color:#1b1b1b,stroke-width:2px
  classDef loop fill:#fff3bf,stroke:#f08c00,color:#1b1b1b,stroke-width:2px
  classDef core fill:#e5dbff,stroke:#6741d9,color:#1b1b1b,stroke-width:2px
  classDef exit fill:#d3f9d8,stroke:#2f9e44,color:#1b1b1b,stroke-width:2px
  classDef err fill:#ffe3e3,stroke:#e03131,color:#1b1b1b,stroke-width:2px
```

<div class="dg-legend">Blue is rollout data, purple is the standard correction, amber is the new penalty, green is the update.</div>

## Claims
- On long-horizon tool-calling agents, the 35B MoE's best checkpoint solves 62.2% of held-out tasks, 14.7 points over the base (sequence mask: +13.0, score centering: +9.1).
- On a reasoning task it matches trainer-inference invariance (TII, porting kernels so both sides compute identically): 56.8% vs 56.6% held-out, AIME 29.2% vs 27.1%.
- Peak rollout-learner divergence is 3.5x the typical level, against 580x for a sequence mask.
- The loss is about ten lines of PyTorch.

## Caveats
Too large a coefficient slows learning; adaptive tuning is future work. The abstract calls the penalty forward-KL and the conclusion reverse-KL.

## Relation to prior pages
Extends [RL for LLMs](rl-for-llms.md). Zero-TIM (11-17) removed the same off-policy gap by making sampler and trainer log-probabilities bitwise identical. REINFORCE-K tolerates the gap instead.

**Source:** [arXiv 2612.27713](https://arxiv.org/abs/2612.27713) · HF Daily Papers 12-18 (`raw/huggingface/2026-12-18-reinforce-k-stable-asynchronous-rl-with-kl-regularized-impor.md`), resurfaced on X
