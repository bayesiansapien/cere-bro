---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.163124+05:30
arxiv_id: 2612.00919
url: https://huggingface.co/papers/2612.00919
arxiv_url: https://arxiv.org/abs/2612.00919
date: 2026-12-17
---

# Residual Ordered Action Tokenization

Action tokenization is essential for autoregressive policies in vision-language-action (VLA) models, serving as the critical interface between continuous control and discrete token sequences in robotic learning. Existing action tokenizers typically require generating the full sequence before decoding, sacrificing decoding flexibility. Ordered approaches such as Ordered Action Tokenization (OAT) address this by enabling progressive decoding and anytime inference. However, OAT relies on a single stage of finite scalar quantization, which inevitably loses fine action details. Simply expanding the vocabulary to compensate increases prediction difficulty and degrades policy performance. To overcome this limitation, we propose Residual Ordered Action Tokenization (ROAT), which enhances ordered action representations through residual refinement without enlarging the vocabulary. It combines Affine Residual Quantization to recover lost action details with Interleaved Pair Modeling to preserve anytime prefix decoding. Together, these designs substantially improve action reconstruction fidelity while retaining flexible autoregressive generation. Extensive experiments across four simulation benchmarks and two physical manipulation tasks show that ROAT achieves lower reconstruction error and outperforms existing baselines in task success rates, improving average simulation success by 9.5 percentage points over OAT. Moreover, these gains come with negligible parameter and computational overhead.
