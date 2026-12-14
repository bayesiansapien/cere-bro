# Empty Mazes Break Reasoning Models (Subbarao Kambhampati) #shorts

**Channel:** Machine Learning Street Talk
**Published:** 2026-12-13
**Source:** https://www.youtube.com/watch?v=do_vUSMnJqw

## TL;DR
Models trained on hard 30x30 mazes fail on "empty" mazes (walls only at the border, start and goal in open space), which A* solves trivially. They burn the whole context and answer wrongly. Long reasoning traces track distance from the training distribution, not intrinsic problem difficulty.

## Key Takeaways
- Easier out-of-distribution problems produce longer, wrong traces.
- More tokens did not mean more reasoning. Token count signals mismatch with training data.

## Architecture & Optimization Mechanics
- Trace length is a usable OOD or uncertainty signal for routing: unexpectedly long generation suggests the model is off-distribution, so escalate or hand off to a classical solver.
- Supports the view that reasoning models are amortized generators, with performance bounded by training coverage (see Kambhampati talk page).

## Grounded Context (Web Enrichment)
Consistent with his published critique of intermediate tokens as "thinking" (arXiv 2504.09762). The mazes result is a short anecdote without numbers here, and a single experiment family, so do not generalize to all frontier models without replication.

## Real-World Application / Actionable Step
- Add a max-reasoning-length budget with a fallback to a symbolic or cheaper deterministic solver. Log trace length vs correctness to calibrate an OOD threshold.
