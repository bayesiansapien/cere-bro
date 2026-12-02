---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.648572+00:00
arxiv_id: 2611.40295
url: https://huggingface.co/papers/2611.40295
arxiv_url: https://arxiv.org/abs/2611.40295
date: 2026-12-01
---

# ThinkerBell: Understanding Before Generation for Track-Conditioned Video Motion Editing

Video motion editing aims to change object or camera motion in a source video while preserving its content. Sparse point trajectories are a convenient way to specify the target motion, yet existing methods treat them only as geometric constraints and leave the generator to infer what motion they imply, which fails under complex edits. We propose to understand the sparse tracks before generation. ThinkerBell couples a vision-language-track reasoner (VLT) to a video generator. We propose VLT, trained on 1.9M track-understanding questions: which scene objects the tracks follow, how the objects and the camera move, and whether the source-target track pairs agree with the given editing instruction. To deliver this understanding to a generator, we design a dedicated learnable coupling that transfers the hidden states of VLT to the generator across their different depths, widths, and token representations. We further introduce a benchmark of real source-target video pairs that separates motion types into object, camera, and joint object-camera motion editing across diverse scenes. ThinkerBell sets a new state of the art in target-video fidelity in every category and in trajectory controllability in all categories that involve camera motion. Analyses show that stronger track understanding yields better generation, and that the gains hold across generators with different trajectory-conditioning mechanisms.
