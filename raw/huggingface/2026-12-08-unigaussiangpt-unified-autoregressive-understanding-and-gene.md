---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.07585
url: https://huggingface.co/papers/2612.07585
arxiv_url: https://arxiv.org/abs/2612.07585
date: 2026-12-08
---

# UniGaussianGPT: Unified Autoregressive Understanding and Generation of Composable 3D Gaussian Scenes

Recent 3D generative models mostly refine whole scenes through diffusion. Autoregressive models offer a complementary paradigm that builds Gaussian scenes step by step from what already exists. Yet the resulting scenes are neither recognizable nor complete, as they carry no semantics and rendering-driven fitting leaves occluded surfaces hollow. We introduce UniGaussianGPT, a unified autoregressive framework that recognizes content as it builds composable 3D Gaussian scenes. Because each cell holds an object fragment, naming it requires the same object-level context that decides what comes next. A per-cell readout therefore predicts categories after each feature token in the shared causal state, adding no tokens. To prevent hollow objects, complete targets and 3D attribute supervision preserve surfaces rendering rarely sees. On 3D-FRONT, UniGaussianGPT achieves state-of-the-art semantic segmentation, visual fidelity, and layout coherence, surpassing dedicated 3D and multi-view segmenters. Ablations further confirm that semantic supervision improves generated layouts.
