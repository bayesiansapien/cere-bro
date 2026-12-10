---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13303
url: https://huggingface.co/papers/2612.13303
arxiv_url: https://arxiv.org/abs/2612.13303
date: 2026-12-09
---

# Compressing Lean Proofs into Faithful and Concise Human Mathematical Language: A Case Study on the Riemann Hypothesis

Levent Alpoge's Lean proof of the Riemann Hypothesis, written with Claude, is a breakthrough that a computer has checked, yet no person can read it: about 71k lines of code and 30k declarations. We want mathematicians to grasp how it proves the Riemann Hypothesis, its key ideas and how they fit together, while still being able to follow any step correctly when they need to. Our starting point is that understanding is compression for a particular reader. Writing this as a rate distortion problem, we identify four choices that must be made before any compression counts as an explanation: in what language, for which reader, at what level of detail, and how much at a time. We set the reader to be a mathematics graduate student, simulated by AI models when we test the explanations, and compress the proof twice. The first compression breaks it into digestible units, the Proof Breakdown: 113 theorems, each summed up in one paragraph from which a model can rebuild its proof, and each written out in full and checked by rebuilding it in Lean. The second, built on the first, is global, the Proof Roadmap: seven boxes that walk through the whole argument at a glance, explain the steps no one would guess, and link each box to the theorems behind it. Along the way, the Lean check found 32 minor issues in the original's names and documentation, none of them a logical error that affect correctness.
