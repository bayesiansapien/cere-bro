---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.26210
url: https://huggingface.co/papers/2612.26210
arxiv_url: https://arxiv.org/abs/2612.26210
date: 2026-12-18
---

# SceneCompiler: Build Less, See Better for Token-Efficient Spatial Reasoning over Videos

Answering spatial questions from monocular video requires inferring 3D relationships from a sequence of partial 2D views. The evidence for a question is scattered across time and viewpoints, so a model must identify the relevant observations and relate them in a common reference frame. Processing the entire video to gather this evidence consumes a large token budget, even though many frames add little new spatial information. We propose SceneCompiler, a training-free framework that answers spatial questions by building only the part of the scene that a question needs. Given a question, SceneCompiler selects a few frames that capture the relevant objects and their surroundings, compiles them into a simplified executable 3D scene, and renders the scene from viewpoints that expose the queried spatial relationships to a vision-language model (VLM). Across GPT, Gemini, and Qwen backbones on ReVSI and MMSI-Video-Bench, SceneCompiler achieves higher accuracy than direct video QA at roughly one third of its end-to-end inference cost. It also matches or exceeds the accuracy of the strongest training-free methods evaluated, at a fraction of their cost.
