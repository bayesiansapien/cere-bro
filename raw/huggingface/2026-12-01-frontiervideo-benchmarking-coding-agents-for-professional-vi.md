---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.649728+00:00
arxiv_id: 2611.39988
url: https://huggingface.co/papers/2611.39988
arxiv_url: https://arxiv.org/abs/2611.39988
date: 2026-12-01
---

# FrontierVideo: Benchmarking Coding Agents for Professional Video Production

Coding agents are extending digital artifact creation from documents and websites to video. Professional video production requires precise control over appearance, layout, timing and motion, yet existing benchmarks struggle to verify these fine-grained requirements reliably. We introduceFrontierVideo, a benchmark of 100 tasks across five production categories, with 20 in each. Each task requires an editable source project and the video it renders, and FrontierVideo grounds its evaluation in the objects that the task specifies. The Reconstruction track covers Visual Recreation, Footage Editing, Motion Fusion and 3D Camerawork. FrontierVideo executes each submitted project and uses a public object contract to verify object-level properties against a reference. The Creationtrack comprises Script Realization tasks, in which a vision-language model (VLM) judge answers screenplay-derived questions about the objects in each shot while design choices remain open. A five-stage pipeline authors each task, fixes its scoring plan before any agent is evaluated and validates it with controls. We evaluate seven agent systems powered by frontier models, each given six hours per task. The strongest system reaches 60.9/100 overall, and none exceeds 26.4 on Motion Fusion. Object-level scores show where systems lose credit, from missing targets in Footage Editing and Motion Fusion to camera framing in 3D Camerawork, and the two tracks rank systems differently.
