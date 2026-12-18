---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.162481+05:30
arxiv_id: 2612.25854
url: https://huggingface.co/papers/2612.25854
arxiv_url: https://arxiv.org/abs/2612.25854
date: 2026-12-17
---

# Tensor Restriction and Next-Token Response in Power Law Graph Attention

Power Law Graph Attention forms a query Gram matrix by contracting the token index. We use OpenAI's Euclidean and arithmetic tensor geometries to study how to recover X^T Y from the polarized Gram map for matrices with sge 2 rows and dge 3 columns. For regrouped N-fold tensor powers with Nge 1, the minimum size of an index shared only by the first input and the output is lceil(d^2/r)^Nrceil. Here r=d(d+1)/2 for ordinary polarization and one less after row centering. Real local linear maps and integer maps on rational coefficients attain this bound. In a final-layer head, we hold the last query, keys and values fixed and perturb the earlier query matrix in directions orthogonal to its column space. The first variation of next-token log odds vanishes. The mixed second variation is a linear image of the centered polarization. In the tied and untied decoders studied, lfloor d/2rfloor+1 prefixes are generically necessary and sufficient for full rank. In five PLDR-LLMs, we fitted one Gram direction per head on 64 validation prefixes of 128 tokens. On 64 test prefixes of the same length, recomputing the centered-logit derivative along this direction retained a median 87.21% of squared derivative energy across 70 heads. On the eighth target sampled per test article, a lower-cost tensor fitted on test retained more energy for one head. Freezing the full map at its validation mean gave a median gain of -0.64% over predicting zero. Reusing the validation mean operator and mean tangent while recomputing attention and the suffix derivative gave 86.37% median gain. At 512 tokens with the same 64 targets and rotary positions restarting at zero, reusing the unscaled 128-token tangent gave negative gains on 69 of 70 heads. Halving the predictions post hoc gave positive gains on all 70. These local measurements do not estimate generation accuracy.
