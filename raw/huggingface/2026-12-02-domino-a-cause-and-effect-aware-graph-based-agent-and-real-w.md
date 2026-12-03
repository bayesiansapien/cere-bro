---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.39488
url: https://huggingface.co/papers/2611.39488
arxiv_url: https://arxiv.org/abs/2611.39488
date: 2026-12-02
---

# DOMINO: A Cause-and-Effect-Aware Graph-based Agent and Real-World Benchmark for Physically Plausible Multi-Turn Image Editing

Instruction-guided image editors can perform requested edits while overlooking their physical consequences. In multi-turn editing, these consequences depend on states established by earlier edits, requiring both physical updates and state preservation. To this end, we propose DOMINO, a training-free, cause-and-effect-aware graph-based agent for physically plausible multi-turn image editing. Our framework consists of two stages: cause-and-effect-aware planning (Stage 1) and physically plausible image editing (Stage 2). In Stage 1, Weaver builds a scene graph of physical states and interactions to support reasoning about physical consequences. Using this graph, Forecaster infers these consequences and constructs an editing plan specifying which attributes to update or preserve. Sentinel reviews the plan for physical plausibility and conflicts between update and preservation requirements, providing feedback for refinement. In Stage 2, Consequence-to-Region Attention (CRA) translates the reviewed plan into spatial guidance for a frozen editor. Each edited image provides the scene state for planning the next turn. We further construct DOMINO-Bench, a real-world benchmark comprising 151 editing sequences with single- and mixed-physics scenarios. It uses photographed outcomes to evaluate physical consequences and cause-and-effect continuity, testing how earlier changes affect later outcomes. Together, the framework and benchmark connect physical reasoning, spatial edit control, and real-world evaluation of state consistency across successive edits.
