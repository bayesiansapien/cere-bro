---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.37545
url: https://huggingface.co/papers/2612.37545
arxiv_url: https://arxiv.org/abs/2612.37545
date: 2026-12-28
---

# Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training

We present Basil 1B, a one-billion-parameter block diffusion language model trained from scratch to reason about mathematics, code and science. Pretraining and fine-tuning used about 89B tokens and 1,500 H200 GPU-hours on a single node, and the whole pipeline, reinforcement learning included, about 2times10^{21} FLOPs, far less than we estimate for the models we compare with. Basil uses uniform-state diffusion inside blocks of 32 tokens, a diffusion transformer whose middle layers are looped, and self-conditioning between denoising passes. After supervised fine-tuning, we post-train it with reinforcement learning, train three domain experts and merge them, rescaling each merged update so that the sum does not break the model. On four reasoning benchmarks, Basil matches diffusion models of 1.7B to 8B parameters trained with 55 to 185 times more compute, and outperforms autoregressive models of its size. Self-speculative decoders and a dedicated inference engine let it commit several tokens per forward pass: it generates about 900 tokens per second on one H200 at its best accuracy, and more than 1,400 in FP8. We describe the full recipe: the training mixtures, what each stage cost, and the role of each component.
