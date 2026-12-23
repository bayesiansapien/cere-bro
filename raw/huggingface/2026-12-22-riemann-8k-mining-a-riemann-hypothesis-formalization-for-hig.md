---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.32252
url: https://huggingface.co/papers/2612.32252
arxiv_url: https://arxiv.org/abs/2612.32252
date: 2026-12-22
---

# Riemann-8K: Mining a Riemann Hypothesis Formalization for High-Quality Verified Training Data

In November 2026, Levent Alpöge released a proof of the Riemann hypothesis developed with Claude, ending a 167-year search. The accompanying library spans more than 17 million lines of Lean. Replaying a proof in this library up to a chosen step recovers both the goal and the facts available to prove it. We use this context to turn intermediate theorems and unfinished proofs into training problems. Four teacher models propose solutions, which we verify in Lean against the original statement. The resulting dataset, Riemann-8K, pairs reasoning with verified formal answers in 8,058 demonstrations drawn from 4,139 theorems. We fine-tune three open-weight models and evaluate them on four public benchmarks. In all twelve comparisons, one attempt after training succeeds more often than four attempts before training. For each model, theorems missed in all four original attempts contribute over three quarters of the gain in mean pass@1. For Qwen3.8-27B, pass@4 rises from 39.34% to 70.49% on miniF2F and from 8.60% to 22.04% on ProofNet. Our project page is at https://github.com/waltonfuture/Riemann-8K.
