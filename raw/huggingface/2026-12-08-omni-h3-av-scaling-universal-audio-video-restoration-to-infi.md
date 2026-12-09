---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10365
url: https://huggingface.co/papers/2612.10365
arxiv_url: https://arxiv.org/abs/2612.10365
date: 2026-12-08
---

# Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons

Unified audio-video restoration faces conflicting failure modes: modern multi-degradation footage suffers blurred typography and over-warmed whites, whereas century-old archival cinema suffers chunk-boundary color flashes and speech enhancers that erase musical accompaniment. Naive unification breaks because text classifier-free guidance drifts chromatically, long bidirectional attention exhausts accelerator memory, and unconstrained acoustic denoising treats violin or singing as structured noise. We present Omni-H3-AV, built on Open-H3 with decoupled visual and acoustic trajectories: a daylight-neutral visual LoRA trained with pixel-space white-balance, anti-clutter, and stroke guards pairs with an optional bounded 3D post-refiner, while a discriminative speech front-end and partial-noise Audio DiT sit behind a semantically vetoed dual-route gate with tonal-notch music protection. Without long-video retraining, training-free 3times 17 stride phase-locking and progressive per-row AdaLN masks sustain flat O(1) accelerator memory across long horizons. Across modern video super-resolution, paired multilingual benchmarks, minute-long archival sound films, and out-of-distribution audio routing audits, Omni-H3-AV eliminates seam flashes, preserves typographic and chromatic neutrality, and cleans dialogue while leaving musical harmonics intact. Code and resources are available at https://github.com/RedRoman/Omni-H3-AV .
