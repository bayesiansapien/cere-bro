---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10752
url: https://huggingface.co/papers/2612.10752
arxiv_url: https://arxiv.org/abs/2612.10752
date: 2026-12-08
---

# Machine-Checked Single-Seed Procedural XOR and Complete Two-Input Boolean Expressivity in Lean 4

Since Minsky and Papert (1969), the exclusive-OR (XOR) parity task has stood as the canonical mathematical obstruction demonstrating that a single affine linear threshold unit achieves at most 3/4 (75%) accuracy without parameterized hidden layers. Preserving that affine impossibility theorem intact, we prove--both formally in the Lean 4 kernel and empirically under continuous Gaussian perturbations--that a single procedural boundary neuron parameterized by one three-scalar coordinate seed Θ= (c_x, c_y, s) over a canonical Quadro (2times 2) sampling aperture resolves XOR, XNOR, and all 16/16 two-input Boolean functions with zero parameterized hidden layers and zero stored synaptic weight matrices. Using exact dyadic rational arithmetic in Q[i] (H=7, R=2, denominator 64), our zero-dependency Lean 4 artifact (XorBoundaryProof.lean, Lean 4.21.0) machine-checks 27 theorems with zero sorry, zero warnings, zero custom axioms, and zero trustCompiler reliance, certifying both the 1969 affine obstruction (over Z^4 and Q^4) and constructive 3-scalar witnesses for all 16/16 Boolean gates under one globally fixed boundedness predicate (ψ_7 = 8, 0 stored threshold bytes; 3 B int8, 12 B float32, 24 B float64). Across 30 Monte Carlo noise batches (12,000 samples/level), a genuine 8-byte SplitMix64 seed on raw float64 bits collapses to 49.50% at σ=10^{-12} (49.87% at σ=0.15) and the optimal max-margin affine perceptron (x_1+x_2>-1) stays capped at 75.00% / 74.80% / 73.17%, whereas our smooth R=256 Quadro neuron (16 B float32 w/τ) holds 95.49%, 91.61%, and 86.55% at σ=0.15, 0.25, 0.35 (30/30 paired wins, p_{Bonf} le 1.03times 10^{-5}). Global scans of 100,000 seeds confirm positive-measure abundance (0.646% log-uniform; 0.209% linear-uniform).
