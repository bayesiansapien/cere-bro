---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.13495
url: https://huggingface.co/papers/2612.13495
arxiv_url: https://arxiv.org/abs/2612.13495
date: 2026-12-10
---

# Effective Lead Time and Decomposition Leakage in Data-Driven Forecasts of Solar Activity Indices

Data-driven forecasts of solar activity indices are often scored on centred-smoothed targets, and many use a signal decomposition. Using a rolling origin over 13 solar cycles and a protocol written before the final runs, we show how both choices change the reported error. First, a nominal horizon h on the 13-month smoothed sunspot number is an effective lead time of h-6 months, and of h-40 days on the centred 81-day F10.7 mean, so errors quoted up to six months ahead belong to zero or negative lead. Second, a variational mode decomposition (VMD) that sees the test period produces an apparent gain. With ridge regression on four modes, the one-month error of the monthly sunspot number falls to 0.50 of its value without decomposition in the pre-specified design and to 0.12 in a variant chosen after the results were seen. Phase-randomised surrogates show the same gain. A causal VMD gives no gain to linear models. A wavelet transform and an ensemble empirical mode decomposition (CEEMDAN) confirm this, while the size of the apparent gain depends on the method. Third, at equal information dates no data-driven model beats a re-implemented McNish-Lincoln forecast that uses the observed months of the target window. A single evaluation on 2023-2026 data repeats the first two results. We propose a minimum reporting protocol.
