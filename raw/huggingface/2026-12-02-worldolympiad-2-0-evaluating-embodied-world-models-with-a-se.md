---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.41757
url: https://huggingface.co/papers/2611.41757
arxiv_url: https://arxiv.org/abs/2611.41757
date: 2026-12-02
---

# WorldOlympiad 2.0: Evaluating Embodied World Models with a Self-Evolving Agent Harness and Continuous Action Evaluation

Evaluating embodied world models requires assessing physical plausibility, 3D geometry, and instruction-aligned behavior across diverse simulators, embodiments, and rollout modes. Existing benchmarks rely on fixed task sets or passive-video judges, which cannot generate new physics-verified tasks or reliably adapt them across incompatible model interfaces--where subtle setup or conversion errors can bias evaluation scores. Meanwhile, prior motion metrics discretize rollouts: action-chunk metrics require explicit action heads and matched control rates, whereas frame judges and 2D tracks cannot recover continuous action trajectories or separate path errors from timing errors. We present WorldOlympiad 2.0, pairing a self-evolving evaluation harness with Continuous Action Evaluation (CAE) on WorldOlympiad's three-track framework. Unlike policy agents that optimize task execution, our harness runs and safeguards the evaluation itself: it synthesizes physics-checked canonical references, adapts them to native rollout interfaces, scores the resulting rollouts, and evolves by turning diagnosed failures into regression-tested updates to its tools, skills, and persistent records under frozen scoring rules. CAE recovers continuous action trajectories directly from RGB videos without action heads or aligned frame rates to score speed-invariant path fidelity and time-aligned velocity-vector fidelity. We evaluate five models on 500 cases each from a pool of 1,100, for 2,500 rollouts in total. LingBot-VA leads the shared dual-arm set, whereas GR00T's simulator-executed rollouts score highly overall yet lowest on CAE--showing that visual ratings can mask severe trajectory errors. Newly collected real-robot demonstrations and rollout videos are included in the supplementary material.
