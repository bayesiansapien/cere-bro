---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.38227
url: https://huggingface.co/papers/2611.38227
arxiv_url: https://arxiv.org/abs/2611.38227
date: 2026-12-02
---

# LoopVGGT: Training-Free Looped Vision Geometry Transformers

Can the geometric predictions of pretrained feed-forward models be improved without retraining or fine-tuning? We investigate training-free looped inference across five geometric foundation models: VGGT, Pi3, Depth Anything~3, MapAnything, and VGGT-Ω. We introduce LoopVGGT, an architecture-aware framework that replays a contiguous block window with damped updates while preserving each backbone's native computation graph, including paired within-view and cross-view attention, specialized or scale tokens, and dense head interfaces. For VGGT, we further incorporate a dual-stream cache update so looping extends to windows containing intermediate DPT readout layers. Across nine static and dynamic benchmarks with one fixed configuration per model, looped inference yields broad aggregate improvements and substantial dataset-level gains, raising VGGT's HiRoom reconstruction F1 from 53.79 to 60.43 and improving all reported reconstruction metrics for MapAnything. We further characterize task-dependent trade-offs, task-specialist alternatives, and retrospective single-source transfer across multiple backbones. Diagnostic analyses on HiRoom show that higher intra-window feature similarity correlates with larger reconstruction gains in VGGT and Pi3, downstream feature-direction deviation separates beneficial from harmful VGGT windows, and consistent cache updates enable effective looping even across internal DPT readout layers. Our code is publicly available at https://github.com/Visionary-Laboratory/LoopVGGT.
