---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.648853+00:00
arxiv_id: 2611.41224
url: https://huggingface.co/papers/2611.41224
arxiv_url: https://arxiv.org/abs/2611.41224
date: 2026-12-01
---

# LiT: Towards Efficient Training for Continual Learning Intelligence

As large language models increasingly serve as personal agents, they must adapt to diverse user needs and evolving environments. Continual learning seeks to enable this adaptation by allowing models to progressively acquire new knowledge and capabilities while retaining what they have previously learned. The computational cost of continual adaptation has motivated the widespread adoption of parameter-efficient training methods such as low-rank adaptation (LoRA). However, sequentially updating a shared LoRA adapter can lead to interference between tasks and catastrophic forgetting, while maintaining task-specific adapters complicates the integration of acquired knowledge into a unified model. This raises a natural question: can parameter-efficient training be achieved by directly updating a small subset of the model's existing weights, without relying on low-rank parameterization? Surprisingly, we find that this is indeed possible. We introduce LiT, a simple yet effective training method that directly optimizes a uniformly random subset of model weight coordinates without imposing low-rank constraints. Under matched trainable parameter budgets, LiT outperforms LoRA in both continual learning and reinforcement learning settings. On TRACE, LiT outperforms LoRA by up to 18.95 points in sequential learning, while reducing performance degradation relative to single-task training by up to 58.2% when merging independently trained updates. Across both settings, LiT also incurs substantially less degradation to general capabilities and safety alignment. In reinforcement learning, LiT outperforms both LoRA and full fine-tuning across all six evaluated settings. These results demonstrate that LiT provides a more effective alternative to LoRA for the efficient training of continual learning.
