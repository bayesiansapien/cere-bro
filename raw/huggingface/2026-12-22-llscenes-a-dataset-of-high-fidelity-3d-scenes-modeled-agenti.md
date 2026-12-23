---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34577
url: https://huggingface.co/papers/2612.34577
arxiv_url: https://arxiv.org/abs/2612.34577
date: 2026-12-22
---

# LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans

We present LLScenes, a collection of editable 3D scenes reconstructed from images of real environments. The models reproduce the captured views and provide a starting point for physical simulation. The first release includes 1,000 outdoor scenes from DL3DV and 1,000 indoor scenes from ScanNet++. For each scene, a coding agent estimates the layout from multiple views and writes Python code to construct the geometry, assign materials, and set up lighting. It then renders the scene from the original camera viewpoints and compares the results with the source images to guide further revisions. We review every scene manually before release. Each Blender project preserves the camera trajectory alongside the geometry, materials, and lighting. Users can edit individual objects, add joints and physical properties, and render the resulting changes from the original viewpoints.
