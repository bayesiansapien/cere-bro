---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.31683
url: https://huggingface.co/papers/2612.31683
arxiv_url: https://arxiv.org/abs/2612.31683
date: 2026-12-22
---

# What Formal and Natural-Language Representations of Mathematics Share: A Lean-Verified Analysis through the Lens of the Platonic Representation Hypothesis

If two theorems have similar representations in Lean, do their English descriptions also have similar representations? This study examines how far this agreement depends on the names of mathematical constants and on the logical structure of the statements. The analysis uses 8,000 mathlib theorems and five frozen encoders applied to both Lean and English, giving 25 encoder pairs. Linear centered kernel alignment (CKA) measures how closely the two sets of representations agree on which theorems are similar. In the main sample of 4,000 theorems, mean CKA was 0.406 for single observations and 0.636 after a reliability correction based on multiple versions of each theorem (CKA*). Hypotheses, criteria and decision rules were fixed before the main analysis. On 1,713 theorems, three interventions could be compared while the English descriptions were held fixed. Replacing non-logical constants with aliases that Lean verified as definitionally equal to the originals reduced CKA* by 0.367 on average; changing a quantifier reduced it by 0.005 and removing a hypothesis by 0.009. Across encoder pairs, the mean relative decrease under alias substitution was 54.2% (95% bootstrap interval 52.3-56.0%). The two structural changes also had little effect on the similarities among Lean representations alone, and encoders trained on Lean or code data did not change this pattern. For these encoders, high linear alignment between Lean and English does not by itself establish sensitivity to changes in logical structure.
