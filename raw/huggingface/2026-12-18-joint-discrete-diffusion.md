---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.29437
url: https://huggingface.co/papers/2612.29437
arxiv_url: https://arxiv.org/abs/2612.29437
date: 2026-12-18
---

# Joint Discrete Diffusion

Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling. Two ideas make this work in practice: a low-rank contextual parameterization of the pairwise transitions that adds little overhead, and a reveal-all objective that scores all missing tokens at once. Standard small-reveal ELBO training rarely reveals neighboring tokens together and therefore weakly supervises token dependence; reveal-all training removes this bottleneck and lets a single head work on any denoising budget. Across four frozen backbones (iLLaDA, Dream, MDLM, and Duo), a single sim100k-parameter head outperforms native decoding in half the steps (1.9times throughput) and matched token entropy. From human text-arena evaluations on iLLaDA, reviewers strongly prefer JoDD over both a 1.7times slower finetuned model and other joint approaches. Finally, a single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly 1.2times faster --- tasks where sampling multiple tokens per step is inherently difficult.
