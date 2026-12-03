---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.37246
url: https://huggingface.co/papers/2611.37246
arxiv_url: https://arxiv.org/abs/2611.37246
date: 2026-12-02
---

# ICAD: Search-based Algorithm for CAD Reconstruction

We propose a search-based approach to CAD reverse engineering that recovers a CAD program from a triangle mesh. Our method outperform state-of-the-art accuracy being generally faster than existing approaches, and running on a standard desktop CPU. The pipeline is multi-stage: First, primitive detectors extract candidate extrusions and revolutions from the target mesh to seed an initial population; a genetic algorithm then searches the program space by mutating the discrete structure, while in each generation, gradient descent refines the continuous parameters of the top half of the population using analytic gradients from a differentiable signed distance field (SDF) evaluator; finally, a post-processing pass prunes negligible features, simplifies profiles, and fits arcs. Our pipeline don't rely on any pre-trained data, although it can use such data inside primitive detector module, and this give additional accuracy when the data is available. On the output our optimizer map CAD model to CadQuery code and takes the form of a construction history: a sequence of features, where each feature extrudes or revolves a 2D sketch (composed of line and arc loops), places it in 3D space, and applies a Boolean union, difference, or intersection.
