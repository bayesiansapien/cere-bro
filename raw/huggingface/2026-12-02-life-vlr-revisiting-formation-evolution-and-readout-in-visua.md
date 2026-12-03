---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.39353
url: https://huggingface.co/papers/2611.39353
arxiv_url: https://arxiv.org/abs/2611.39353
date: 2026-12-02
---

# LIFE-VLR: Revisiting Formation, Evolution, and Readout in Visual Latent Reasoning

Visual latent reasoning uses continuous hidden states as intermediate representations and has shown promising gains on multimodal tasks. However, existing systems rely on untested assumptions about where latent states should be extracted, whether they need to change across steps, and what information the model can utilize from them. We systematically examine these assumptions across the three stages of a latent state's lifecycle: formation, evolution, and readout. Specifically, we find that (1) during formation, earlier decoder layers retain stronger visual alignment and often outperform the default final layer as state sources; (2) during evolution, cross-step state variation is not required, whereas preserving visual focus improves accuracy even as state diversity decreases; and (3) during readout, task information is retained in latent states yet underutilized for answer prediction, creating a critical bottleneck alongside visual recovery. Guided by these findings, we propose a unified training procedure that combines visually aligned layer selection, visual subspace grounding, and a staged curriculum for visual and task readout. Across nine benchmarks, two frameworks (LVR and MONET), and three backbones spanning 3B to 27B parameters, our approach improves accuracy in 51 of 54 comparisons by up to 17.35 percentage points and maintains gains after reinforcement learning.
