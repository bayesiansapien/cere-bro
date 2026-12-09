---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2611.35389
url: https://huggingface.co/papers/2611.35389
arxiv_url: https://arxiv.org/abs/2611.35389
date: 2026-12-08
---

# CarryQ: Temporal Error Compensation for Robot Action Tokenization

Accurately reconstructing individual robot actions does not necessarily preserve the motion commanded by their sequence. In fine manipulation, small quantization errors can reinforce across successive movements, producing substantial cumulative discrepancies that pointwise accuracy fails to capture. We investigate this temporal error structure in robot action tokenization and introduce CarryQ, a residual-feedback encoder that enables later token choices to compensate for earlier rounding errors without changing the codebook, decoder, or token budget. Our error decomposition reveals how stronger cross-time cancellation reduces cumulative command error even when pointwise distortion increases. Across scalar, vector-codebook, and native Praxis tokenization, CarryQ improves matched-budget replay success by 8.84 to 30.67 percentage points, with further gains observed across closed-loop robot policies. At 8 bits, mean simulated USB-C and charger insertion success improves from 15.42 percent to 43.33 percent. On a physical robot, completed charger connections increase from 6 percent to 36 percent at 4 bits and from 16 percent to 42 percent at 6 bits. These findings establish temporal error coordination as an important design principle for robot action tokenization, extending beyond the conventional objective of pointwise reconstruction accuracy.
