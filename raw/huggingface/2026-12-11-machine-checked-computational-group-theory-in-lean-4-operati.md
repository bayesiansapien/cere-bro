---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2609.38492
url: https://huggingface.co/papers/2609.38492
arxiv_url: https://arxiv.org/abs/2609.38492
date: 2026-12-11
---

# Machine-Checked Computational Group Theory in Lean 4: Operational Schreier-Sims Stabilizer Chains, BSGS Sifting, and Backtrack Ordered Partitions

We present gap-lean4-port (Phase 1-2, codebase release v0.2.0), a machine-checked formalization of operational discrete algebra and permutation group algorithms in Lean 4 (v4.28.0) and Mathlib (v4.28.0). While modern proof assistants contain rich abstract algebraic hierarchies, executable algorithms used in computer algebra systems, including Charles Sims' Schreier-Sims stabilizer chains, inverse transversal lookup tables, and partition-backtrack cell refinement, remain largely unformalized in dependent type theory. We formalize the operational core of six GAP modules (lib/stbc.gi, lib/partitio.gi, lib/zmodnze.gi, lib/zmodnz.gi, src/permutat.cc, and the finite simple group Atlas), establishing 100 machine-checked theorems (41 across four GAP library modules, 21 in the permutation kernel, and 38 in the Atlas module) with zero sorry placeholders and zero custom axioms beyond Lean 4's standard foundations (propext, Classical.choice, Quot.sound). Specifically, we verify: (1) stabilizer level structures (StabLevel, StabChain) and incremental transversal extension invariance (extendSchreierPoint_invariant); (2) Schreier sifting (siftOneLevel, siftFull), pointwise base fixation (siftFull_fixes_all_basePoints), and sound-and-complete BSGS membership testing (membershipTestKnownBase_iff_mem); (3) ordered partition refinement (splitCellByPred) with disjointness, membership exactness, and length conservation; (4) cyclotomic residue extensions (ZmodnZepsObj) with exact cardinality n^m (card_eq); (5) constructive Extended Euclidean Bezout inverses (inverseOpExec) over Z/nZ; and (6) array-backed permutations (GapPerm) together with verified factorizations of all 26 sporadic simple groups.
