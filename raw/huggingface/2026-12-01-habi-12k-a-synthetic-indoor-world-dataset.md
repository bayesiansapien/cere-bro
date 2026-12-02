---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.766709+00:00
arxiv_id: 2611.37118
url: https://huggingface.co/papers/2611.37118
arxiv_url: https://arxiv.org/abs/2611.37118
date: 2026-12-01
---

# HABI-12K: A Synthetic Indoor World Dataset

We introduce HABI-12K, a large-scale synthetic dataset for scene-level 3D learning, comprising 12,081 indoor scenes across 15 major categories and 75 minor categories. The collection covers residential, commercial, and public spaces drawn from professionally authored interiors. To consolidate these environments, we convert scenes from heterogeneous sources, including 3ds Max and Unity, into a common Blender format, enabling consistent scene processing, rendering, and geometric annotation. An agent-in-the-loop pipeline supports scene-specific repairs, camera trajectory planning, and deterministic quality checks. Along continuous camera trajectories, we render 2.16 million path-traced panoramas paired with metric ray depth, world-space shading normals, and exact camera poses. Full-sphere observations allow perspective views with different orientations and fields of view to be sampled at the same camera positions without additional rendering, supporting flexible input configurations across tasks. We further introduce HABI-BENCH, which evaluates geometry models and view synthesis models on 117 test scenes, measuring camera estimation, depth prediction, and novel view synthesis across scene groups and input-view budgets. The dataset is available in https://huggingface.co/datasets/Inception3D/HABI-12K.
