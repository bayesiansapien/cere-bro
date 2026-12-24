---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.30107
url: https://huggingface.co/papers/2612.30107
arxiv_url: https://arxiv.org/abs/2612.30107
date: 2026-12-23
---

# When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation

Selecting among models with similar performance can require many evaluations, especially when rare large losses affect their ranking. We study how evaluating models on common inputs changes the optimal rate of selection by Expected Shortfall (ES), the average loss over a fixed upper-tail fraction, and what remains achievable from independent evaluations. For K candidates and one reference, we characterize model selection under synchronized evaluation on common inputs and independent evaluation, using the same marginal loss distributions and n observations per model. The reference loss has a bounded pth moment, with 1<p<2, while differences between candidate and reference losses on the same input have uniformly bounded L^r norms, with 2le rleinfty. Over this class with fixed moment bounds, we establish matching minimax rates for expected simple regret, defined as the expected ES gap between the selected candidate and the best candidate. The rates are log K/n under synchronized evaluation and (log K/n)^{γ(p,r)} under independent evaluation, where γ(p,r)=p(1-1/r)/(p+2-2p/r)<1/2. The slower minimax rate under independent sampling persists with bounded loss differences, even when the reference distribution and all population quantiles at the ES level are known. In controlled experiments, we compare how many evaluations are needed to select the best model with the same accuracy. As models become closer in tail risk, this number grows faster with independent samples than with shared inputs. On held-out medical claims, synchronization raises correct-selection probability from 0.144 to 0.831 at equal cost. We also find gains on language model benchmarks and in selecting SPX option hedges. These results guide evaluation design: coordinating inputs across models can reduce the budget needed to achieve a given expected ES gap from the best candidate.
