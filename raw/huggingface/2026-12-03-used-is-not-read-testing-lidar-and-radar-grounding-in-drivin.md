---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.128948+00:00
arxiv_id: 2612.01612
url: https://huggingface.co/papers/2612.01612
arxiv_url: https://arxiv.org/abs/2612.01612
date: 2026-12-03
---

# Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs

When poor lighting or blur hides camera detail, LiDAR and radar can still give driving vision-language models (VLMs) distance and motion measurements. Their benefit depends on how accurately the model reports them, but altering or removing an input shows only that it is used, not that it is read. We ask whether VLMs report these measurements accurately and how representation, training, and degraded or missing inputs affect their reporting. We introduce READ (Replace, Erase, Anchor, Degrade), which replaces, removes, and degrades inputs and compares answers with rule-based and trained reference readers given the same evidence. READ evaluates task accuracy, measurement reporting, sensor dependence, and robustness together, exposing failures that accuracy alone can miss. We also introduce Unboxed, a benchmark asking whether LiDAR-observed road regions contain obstacles missing from the supplied detections. We give a VLM the same top-down grid of laser-beam returns as learned vectors, an image, or text. Its answers use this grid but only partly read it. Under simulated camera darkening and blur, a grid-as-text model reaches 69.1% balanced accuracy, 14.1 points above a baseline without the grid but below a reference reader given the queried region (94.0%). Replacing the grid with another scene's lowers its accuracy by 17.2 points, yet answers follow the replacement at a balanced rate of only 63%. Reconstruction training can lower the accuracy of learned vectors. Fogging cameras and LiDAR lowers grid-text accuracy to 51.7% and degrades even the reference readers. For learned vectors, removing cameras costs more than replacing them, overstating dependence on camera content. Learned object vectors report motion direction more reliably than velocity, while a larger VLM given the target object reports distance and motion.
