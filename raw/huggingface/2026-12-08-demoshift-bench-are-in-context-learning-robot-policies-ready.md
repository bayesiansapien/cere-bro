---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.08887
url: https://huggingface.co/papers/2612.08887
arxiv_url: https://arxiv.org/abs/2612.08887
date: 2026-12-08
---

# DemoShift-Bench: Are In-Context Learning Robot Policies Ready Beyond Curated Demonstrations?

In-context learning (ICL) enables robot policies to perform unseen tasks from a human demonstration video without task-specific training. Existing evaluations rely on curated videos closely matched to the robot's workspace. We ask whether these policies can follow casual everyday recordings and adapt to changed execution conditions. To this end, we introduce DemoShift-Bench, which pairs real human recordings with manipulation tasks and applies controlled shifts along five axes: camera viewpoint (top-view, third-person, and handheld), execution speed (2x or 0.5x), distractors in the demonstration or scene, specification (repetition, collision avoidance, or arm selection), and cross-modal conflicts between video and text. Evaluating both ICL policies and frontier agentic vision-language model (VLM) policies on DemoShift-Bench reveals a 12-14%p average success drop under shifts and exposes three key limitations. First, earlier video-conditioned vision-language-action (VLA) policies rely mainly on text instructions rather than human demonstration videos. Second, current ICL policies that do use the video still fail to reproduce demonstrated actions precisely, resolve object and instance ambiguity, or follow added specifications and cross-modal overrides. Third, frontier agentic VLM policies handle visual shifts, arm selection, and cross-modal conflicts far more reliably, yet still fail to repeat tasks, avoid collisions, or adjust execution speed, and incur high token costs.
