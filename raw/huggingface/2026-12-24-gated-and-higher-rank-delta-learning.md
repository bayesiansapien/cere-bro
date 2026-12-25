---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.38228
url: https://huggingface.co/papers/2612.38228
arxiv_url: https://arxiv.org/abs/2612.38228
date: 2026-12-24
---

# Gated and Higher-Rank Delta Learning

Deep Delta Learning (DDL) corrects one key-value prediction per sublayer, leaving the residual state unchanged in directions orthogonal to the key. We derive two extensions from a common weighted ridge regression objective. In Gated Delta Learning (GDL), a ridge penalty scales the entire incoming state by γ_l=1-η_lλ_l. DDL-2 jointly corrects the r most recent predictions with an update of rank at most r. GDL-2 combines both extensions. For the resulting update, we derive a descent condition and the spectrum of the homogeneous operator. At a fixed pretraining budget, GDL-2 achieves the lowest LAMBADA perplexity when its learned window weights initially favor the current key. Initializing those weights equally gives the highest mean accuracy on BABILong QA1-QA5 with distractors. Rank-1 GDL leads on MQAR and StateBench. The trained models rely on directions that carry little energy. Across four windowed checkpoints, the leading singular component captures 95.8-98.7% of correction energy on average. Keeping only that component raises next-token loss on every tested window, even after we restore the original norm. A layer's influence can also persist as its write fades. Gating reduces the fraction of a write retained six layers later, yet skipping the source layer changes later updates by similar amounts with and without the gate.
