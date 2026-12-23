---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.32296
url: https://huggingface.co/papers/2612.32296
arxiv_url: https://arxiv.org/abs/2612.32296
date: 2026-12-22
---

# The Evidence Is Not in the Pixels: Code-Rendered AI Video and the Limits of Artifact-Based Detection and Labeling

A growing share of AI-generated video is produced not by sampling pixels from a visual generative model, but by having a large language model (LLM) write code that a weight-free deterministic engine (e.g., Manim, Remotion, Blender) renders locally. We show that for this code-rendered paradigm, AI involvement leaves no generator trace in the distributed pixels, so governance anchored on the finished artifact (post-hoc detection, pixel watermarking, service-side implicit labels) is aimed at the wrong place rather than merely underpowered. Because deterministic rendering is many-to-one, programs that render to the same output have zero total variation distance, bounding any pixel-only classifier at chance; we give a reproducible pair of structurally distinct programs (character similarity 0.094) that render to bit-identical frames and MP4 files. In a controlled three-way comparison of human After Effects work, single-pass LLM-coded rendering, and commercial diffusion video across two motion-graphics scenes, static-background shimmer is exactly zero for both human and code-rendered clips while isolating diffusion (AUROC 1.00). Across four public detectors, including our re-implementation of the training-free D3 statistic, seven of eight detector-scene comparisons score the code-rendered clip as equally or less AI-like than the human-made one, and the remaining difference is negligible beside the gap to diffusion. Auditing the IPTC digitalSourceType vocabulary used by C2PA, we show why honest declarers of code-rendered video have no valid category, and propose evidence locus (artifact-resident versus process-resident) as a classification dimension orthogonal to trained-model involvement, with explicit limits on what process records can prove.
