---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11792
url: https://huggingface.co/papers/2612.11792
arxiv_url: https://arxiv.org/abs/2612.11792
date: 2026-12-09
---

# Seeing Is Not Using: Revisiting Visually Grounded Reasoning in Multimodal Reasoning Models

Visually grounded reasoning writes the coordinates of the image regions it refers to into the reasoning chain, with the expectation that reasoning tied to explicit regions is more accurate. Existing evidence for this expectation is confounded: most methods fine-tune instruct models, build their traces by distilling from a stronger teacher or synthesizing from annotations, and evaluate on a few categories without a text-only baseline trained on the same samples. We revisit visually grounded reasoning with a controlled testbed built on a multimodal reasoning model, which already reasons at length. On the same training questions, we construct traces from the model itself, from a stronger teacher, and from scene graphs. We pair each grounded trace with a text-only copy that has its boxes removed, train all variants with the same recipe, and evaluate them on 17 benchmarks spanning eight capability groups. The trained models generate accurate boxes, yet for all three trace sources, grounding changes the average score by at most 0.2 points. The only clear gain is on counting with synthesized traces. The trace source, in contrast, moves the average score by up to 2.5 points. Our analysis indicates that the model learns accurate grounding, but mostly the format of grounded reasoning. The boxes point to regions the model already attends to, the reasoning that follows depends on the coordinates far less than on the words, and the boxes add coordinates to the reasoning rather than reasoning steps. These findings suggest that grounding helps only when the subsequent reasoning is conditioned on it. We release our code and the constructed training data to support fair comparison in future work.
