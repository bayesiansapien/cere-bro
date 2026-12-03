---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.36206
url: https://huggingface.co/papers/2611.36206
arxiv_url: https://arxiv.org/abs/2611.36206
date: 2026-12-02
---

# ReWorldBench: Evaluating Code-Based Reconstruction and Editing of Realistic 3D Scenes

Reliable 3D scenes provide a foundation for interactive experiences and embodied simulation. Coding agents offer a flexible way to build and edit these scenes through executable programs that describe geometry, appearance, and layout. These tasks, however, require not only executable code and convincing renderings, but also coherent layouts and physically plausible object relationships. Assessing these requirements is challenging, since spatial relationships are complex and meshes are often not clearly grouped into objects. We introduce ReWorldBench, a benchmark for code-based reconstruction and editing of realistic 3D scenes. First, we construct a dataset using a multi-agent pipeline for reference-image analysis and a three-stage workflow for Blender Python code generation, yielding 50 scenes across 20 categories with 2,350 assets. Second, we define three complementary tasks: image-conditioned reconstruction, asset-constrained layout, and instruction-guided editing. Together, they comprise 200 task instances spanning indoor and outdoor environments. Third, we establish a task-specific evaluation framework that assesses execution validity, task fulfillment, visual quality, and physical plausibility. Experiments on eight frontier coding agents show that, while leading agents reliably produce executable code, no single agent excels across all three tasks. These results highlight the gap between executable code and visually faithful, physically plausible, and controllable 3D scenes.
