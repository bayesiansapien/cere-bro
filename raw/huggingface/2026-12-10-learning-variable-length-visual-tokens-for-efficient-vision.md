---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.06803
url: https://huggingface.co/papers/2612.06803
arxiv_url: https://arxiv.org/abs/2612.06803
date: 2026-12-10
---

# Learning Variable Length Visual Tokens for Efficient Vision Language Models

Image tokens account for much of the compute cost of vision language models (VLMs), particularly at high resolution. Prior research has sought to reduce this cost by pruning tokens deemed redundant or uninformative, primarily through training-free approaches focusing on general visual understanding tasks. In this work, we show that these approaches incur substantial accuracy losses on text-rich images, where they are outperformed by a simple finetuning strategy that pools consecutive fixed-size groups of image tokens. However, fixed pooling is fundamentally limited in that it compresses all regions uniformly, despite differences in the amount of information they might contain. We introduce VLVLM, a training-based approach that dynamically chunks image tokens using a lightweight boundary predictor. At 4x compression (i.e., using only 25% of the original image tokens), VLVLM retains 89% of the uncompressed models' performance on text-heavy visual benchmarks and outperforms both fixed pooling (87%) and training-free compression (82%), while preserving 99% performance on general tasks. Notably, the advantage persists under a more aggressive 8x compression: we obtain 85% retention compared with 81% for fixed pooling. These gains hold across VLM families, image encoders, and language model sizes (up to 14B). Further analyses show that the learned boundaries are semantically meaningful, aligning closely with text-rich regions. Code: https://github.com/skai-research/VLVLM. Website: https://yusen-peng.github.io/VLVLM-website.
