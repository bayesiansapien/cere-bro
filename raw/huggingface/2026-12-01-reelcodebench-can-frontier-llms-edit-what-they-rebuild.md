---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.767506+00:00
arxiv_id: 2611.36565
url: https://huggingface.co/papers/2611.36565
arxiv_url: https://arxiv.org/abs/2611.36565
date: 2026-12-01
---

# ReelCodeBench: Can Frontier LLMs Edit What They Rebuild?

Large language models increasingly create visual content by writing code, and motion-graphics videos are a natural target: many are already produced as programs in HTML, SVG, Canvas, or Three.js. Code makes a video editable, yet no benchmark tests whether a model can recreate a video from pixels alone and then edit its own program on request. We introduce ReelCodeBench, a benchmark for code-based video reconstruction and editing. Given only a reference video, a model writes a program that reproduces it, and then edits that program following a natural-language instruction. ReelCodeBench contains 420 videos, ranging from few-second motion clips to three-minute explainer animations across six content types and six visual forms, each paired with an editing task, for 844 edit requirements organized into a Where/When/How taxonomy of spatial, temporal, and appearance edits. Since edited videos have no ground truth, we score each task with a rubric answered by a vision-language model from rendered frames: completion questions for each change inside its time window, keep items for content that must stay unchanged, and an overall quality rating. This separates missed edits, wrong edits, and collateral damage. Evaluating sixteen code-generating models and two diffusion video generation models, we find that reconstruction errors carry into editing, that motion and timing are the main bottleneck in both stages, and that even the best editor keeps only about 60% of what it should.
