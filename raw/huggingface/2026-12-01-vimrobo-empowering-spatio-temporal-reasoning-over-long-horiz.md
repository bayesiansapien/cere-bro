---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.653848+00:00
arxiv_id: 2611.37268
url: https://huggingface.co/papers/2611.37268
arxiv_url: https://arxiv.org/abs/2611.37268
date: 2026-12-01
---

# VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction

Reasoning over long-horizon embodied experience requires models to understand how visual evidence relates to motion, location, and time. However, existing methods reconstruct scenes or build explicit scene graphs offline, providing limited flexibility for organizing task-relevant evidence across instances within the model's context. We introduce VimRobo for online, in-context reconstruction of task-relevant scene relations. Our pilot study examines how memory representations and retrieval perspectives influence evidence localization and end-to-end accuracy. Building on these findings, we propose visual and motion memory from embodied experience and design multi-perspective memory retrieval to distinguish semantically similar observations using spatial or temporal task anchors. We further introduce in-context scene relation reconstruction, using task-specific skills to organize and visually verify retrieved evidence within this memory, shaping the agent's context for reasoning about scene relations. For training and evaluation, we develop a Q&A synthesis pipeline and construct RoboMemBench to assess cross-instance reasoning. Experiments on various embodied memory benchmarks demonstrate gains over baselines in descriptive, spatial, and temporal reasoning. Our code is available at https://github.com/AtomRecur/VimRobo.
