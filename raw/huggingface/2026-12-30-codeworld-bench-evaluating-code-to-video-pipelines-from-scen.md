---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45348
url: https://huggingface.co/papers/2612.45348
arxiv_url: https://arxiv.org/abs/2612.45348
date: 2026-12-30
---

# CodeWorld-Bench: Evaluating Code-to-Video Pipelines from Scene Construction to Video Synthesis

In code-to-video generation, a coding agent writes a scene program whose rendering guides video synthesis. Providing a reference animation lets us test how well a generator follows a plan, but creating that plan is itself part of the task. To evaluate the full pipeline, we introduce CodeWorld-Bench, which pairs recordings of the intended shots with editable reference programs across six task families. Each program renders a common guide for comparing generators on the same shot. Replay shows which requested actions occur and what the camera captures at sampled times. We assess the final video separately for task satisfaction and fidelity to the guide. Our evaluation covers 12 coding agent configurations and ten video generators. For the six generators that support direct generation, the pipeline with untextured agent-built guides raises the mean task score by 25.17 points out of 100, about two thirds of the gain with reference guides. Generators also reproduce errors in the plans they follow. We change one event in each of ten reference programs while keeping the request fixed. Across four generators, we detect the specified violation in 31 of 40 videos from edited guides and in none of the 40 controls.
