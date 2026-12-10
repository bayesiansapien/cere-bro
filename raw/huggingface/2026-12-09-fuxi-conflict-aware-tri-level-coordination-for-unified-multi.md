---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.09674
url: https://huggingface.co/papers/2612.09674
arxiv_url: https://arxiv.org/abs/2612.09674
date: 2026-12-09
---

# Fuxi: Conflict-Aware Tri-Level Coordination for Unified Multimodal Understanding and Generation

Unified multimodal models aim to understand, generate, and edit visual content within a single network, so that the same visual knowledge can support perception, reasoning, and synthesis. In practice, however, understanding and generation place different demands on a shared backbone: understanding emphasizes high-level semantics, whereas generation requires fine-grained spatial detail. In our gradient analysis, the two tasks show little conflict in their optimization directions, as their gradients remain nearly orthogonal. The conflict lies instead in their competing demands on the shared network: the two tasks prefer different depths and compete for the same feed-forward capacity. Based on these observations, we present Fuxi, a unified model that coordinates the two tasks at three levels, keeping a shared backbone while giving understanding and generation tokens their own pathways. At the depth level, Role-Queried Attention Residuals let understanding and generation tokens adaptively fuse features from different depths for their respective functions. At the width level, Role-Pooled Mixture-of-Experts provide separate understanding and generation expert pools to allocate capacity to each task. At the representation level, an End-to-End Unified VAE trains the autoencoder inside the model, so that a single latent space shaped by understanding and reconstruction serves every task. With one backbone and shared visual representations, Fuxi handles image understanding, generation, and editing; each of the three modules improves both understanding and generation, and the full model achieves strong performance across a wide range of understanding and generation benchmarks.
