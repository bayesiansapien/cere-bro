---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.04347
url: https://huggingface.co/papers/2612.04347
arxiv_url: https://arxiv.org/abs/2612.04347
date: 2026-12-04
---

# TTT-Drive: Test-Time Scene Memory for Feed-Forward Dynamic Urban Reconstruction

Feed-forward reconstruction of urban driving scenes must aggregate synchronized multi-camera observations over long temporal horizons while preserving moving traffic participants. Existing methods often rely on global cross-view attention, whose quadratic cost becomes prohibitive for long driving clips. We present TTT-Drive, a local-to-global framework tailored to this structure: views synchronized at each timestep first exchange spatial evidence, and the resulting features are then aggregated into a TTT fast-weight memory. This hierarchy bounds explicit attention while enabling long-range temporal aggregation. To model motion, we separate static and dynamic Gaussians, propagate dynamic instances using object-motion cues, and apply dynamic-region and temporal-warp supervision. On long-horizon nuScenes and zero-shot Waymo and Argoverse 2 evaluations, TTT-Drive outperforms the evaluated baselines in full-image and dynamic-region quality while remaining feasible at horizons where several attention-based methods run out of memory. Our project page: https://aim-uofa.github.io/TTT-Drive/
