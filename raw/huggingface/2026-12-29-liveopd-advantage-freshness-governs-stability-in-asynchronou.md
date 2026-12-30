---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.42984
url: https://huggingface.co/papers/2612.42984
arxiv_url: https://arxiv.org/abs/2612.42984
date: 2026-12-29
---

# LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation

Asynchronous on-policy distillation removes the straggler waits of training a student model on its own rollouts with teacher feedback, but stale rollouts destabilize reverse-KL learning. Across 60 math runs and 64k-context multi-turn agents using one teacher score per token, we compare keeping the student probability live inside the advantage against rebuilding rollout KV caches after weight updates. We show that the advantage baseline, not the KV cache, governs stability. Blending the stale rollout baseline (α=0) with the live trainer baseline (α=1) yields an exact gradient decomposition: any α<1 repels the student from the sampling policy, while α>1 adds a stabilizing anchor toward it. Off-policy drift drops 569times across α=1 on non-thinking math (stabilizing by α=0.5 on thinking math), whereas stale baselines cause delayed oscillation and heavy length truncation. Rebuilding KV caches gives no reliable gain at α=1 and fails to prevent instability or truncation bloat at α=0. Retaining KV caches with live baselines (α=1.0 on agents; α=1.25 on math at LR=10^{-6}, shifting toward α=2.0 at 10^{-5}) matches synchronous distillation while running 2.19times--2.25times faster on math and 6.06times--6.31times faster on 64k agents.
