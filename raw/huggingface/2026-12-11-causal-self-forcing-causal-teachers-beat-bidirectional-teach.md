---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2611.38678
url: https://huggingface.co/papers/2611.38678
arxiv_url: https://arxiv.org/abs/2611.38678
date: 2026-12-11
---

# Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation

Current few-step autoregressive video world models are predominantly distilled with Distribution Matching Distillation (DMD) from bidirectional teachers, which are architecturally mismatched with their causal students. Causal teachers avoid this mismatch, yet they have so far yielded weaker students. This gap is commonly attributed to the teacher's own poor sampling: errors accumulate over multi-step autoregressive generation and are thought to propagate from the teacher to the student. We challenge this belief with a simple observation: in DMD, the causal teacher never generates videos itself; it only scores student rollouts. Whereas sampling on clean context accumulates errors, scoring does not have to: such error propagation can be substantially mitigated if the teacher avoids scoring student rollouts under a clean yet drifted context. Motivated by this insight, we propose Causal Self Forcing (CSF), which lets a Diffusion-Forcing (DF) teacher score on-policy student rollouts under a heavily noised history context, where rollout errors are largely masked rather than propagated. Built on Wan2.2-5B, our few-step CSF student outperforms strictly matched distillation baselines with either bidirectional or causal teachers, and surpasses its own multi-step teacher. In minute-long generation, its advantage widens further, and it even matches or exceeds substantially larger world models.
