---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.29132
url: https://huggingface.co/papers/2612.29132
arxiv_url: https://arxiv.org/abs/2612.29132
date: 2026-12-18
---

# Recurva: Explicit Recursive Self-Improvement via Nested Loops

Recursive self-improvement (RSI) promises AI systems that strengthen not only their task performance, but also the mechanism that produces subsequent improvements. In practice, however, this recursive effect is rarely explicit: task gains alone cannot distinguish a better system from a better improver, gains are hard to attribute when system states, tasks, and budgets vary, and feedback consumed during optimization can mask poor generalization. We introduce Recurva, an infrastructure for designing, executing, debugging, and auditing RSI algorithms. At its core is an algorithm-independent nested-loops protocol: each layer encapsulates a self-contained self-improvement loop, while an outer layer optimizes the improvement mechanism beneath it and evaluates each candidate by executing that inner loop. Recurva realizes this protocol through modular loop layers that separate method-visible feedback (X) from sealed held-out evaluation (Y), paired with cross-layer nesting policies, hierarchical resource accounting, immutable snapshots, and persistent event logs. As a case study, we instantiate Harness^2, a two-layer harness-improvement algorithm, on Recurva: it raises the reproduction rate on CyberGym from 28.47% to 42.87%, yet yields no significant gain on Harvey LAB, where objective online feedback is absent and baseline headroom is scarce. A/B testing a held-out retention rule reveals that the filtering threshold falls within measurement noise and inner-loop updates overfit visible feedback without generalizing to held-out tasks, illustrating how Recurva turns RSI from an implicit aspiration into an explicit, diagnosable experiment. Recurva will be open-sourced to support systematic and transparent RSI research.
