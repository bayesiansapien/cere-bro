---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.36271
url: https://huggingface.co/papers/2612.36271
arxiv_url: https://arxiv.org/abs/2612.36271
date: 2026-12-23
---

# RwR: Reconstructing High-Resolution Features without Reconstruction Loss

Universal feature upsamplers recover high-resolution (HR) features from arbitrary vision foundation models (VFMs), which is done by aggregating low-resolution (LR) features with a predicted kernel. Here, the kernel alone determines how LR features are aggregated, making it a key component in universal feature upsampling. However, existing methods supervise the kernel only by proxy through an output-level reconstruction. This leaves room for shortcuts such as RGB appearance or spatial proximity. In constrast, we find that a desirable kernel that aggregates LR features by semantic coherence is already available: a kernel directly built from the HR-LR feature affinity. We refer to this as the oracle kernel and show that, oracle kernels already outperform recent state-of-the-art learned feature upsamplers, even without any training. Inspired by this, we propose Reconstruction without Reconstruction loss (RwR), which directly supervises the predicted kernel with oracle kernels. As a result, RwR learns kernels that transfers across VFMs, significantly outperforming prior universal upsamplers; and also favor semantically coherent regions rather than low-level shortcuts.
