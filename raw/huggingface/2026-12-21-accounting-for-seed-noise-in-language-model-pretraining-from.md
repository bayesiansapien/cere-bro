---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.30317
url: https://huggingface.co/papers/2612.30317
arxiv_url: https://arxiv.org/abs/2612.30317
date: 2026-12-21
---

# Accounting for Seed Noise in Language Model Pretraining: From Checkpoint Spread to Proxy Recipe Rankings

Small-scale language model pretraining routinely guides billion-parameter recipe and architecture choices, yet cost-saving shortcuts often obscure random seed noise. Separating genuine gains from seed noise hinges on three sequential questions: whether cross-seed variance can be estimated from one run, which random sources multi-seed runs must vary, and when few-seed proxy rankings support scaling up. Combining formal bounds with four public multi-seed suites and a controlled crossed grid, we link these stages into one evaluation framework. (1) Within-run checkpoint spread cannot certify high cross-task correlation at few-seed budgets, and its error-bar bias flips sign between discrete accuracy and log-perplexity even after linear detrending, requiring direct multi-seed runs. (2) Two-way variance decomposition and our crossed grid show that single-source runs leave all-source floors unidentified at any seed count while cross-recipe heteroscedasticity rules out variance pooling, requiring bundled or crossed seeds with recipe-specific variances. (3) Using those variances, dependence-aware Welch testing separates pairwise transfer, certified winners, and top-1 picks, while target-free SNR_{sep} tracks observed pairwise transfer at Spearman +0.839 on single-run 8.7B Datablations targets and +0.813 on DataDecide. Together, these bounds, designs, and diagnostics turn heuristic proxy shortcuts into principled pretraining experiments.
