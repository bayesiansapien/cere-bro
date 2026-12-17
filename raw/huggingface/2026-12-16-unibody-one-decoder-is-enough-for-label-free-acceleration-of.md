---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.24195
url: https://huggingface.co/papers/2612.24195
arxiv_url: https://arxiv.org/abs/2612.24195
date: 2026-12-16
---

# UniBody: One Decoder Is Enough for Label-Free Acceleration of SAM 3D Body

Whole-body 3D human mesh recovery pipelines such as SAM~3D~Body have set a strong standard for accurate 3D reconstruction from a single image. Their accelerated successors have aimed at speeding up this reconstruction without sacrificing accuracy. However, they remain architecturally bottlenecked: by decoupling body and hand estimation, these methods encode two high-resolution hand crops per person, decode them separately, and then combine their outputs through heuristic functions. This per-person branching limits not only the throughput, but also the scaling to multi-person scenes. We present UniBody, a unified, single-decoder design that discards the separate hand decoder and heuristic fusion, feeding tokens from one body crop and two low-resolution hand crops directly into the body decoder. UniBody is distilled from Fast SAM~3D~Body on unlabeled images and reads around a third of the vision tokens, while outperforming or matching its teacher within a small pre-defined margin on all metrics and benchmarks. We demonstrate that single-decoder unification enables aggressive token reductions: UniBody runs 1.8times faster than Fast SAM~3D~Body for one person and 3.1times for 16 (8.9times and 7.5times faster than SAM~3D~Body). It also needs 2.3times less GPU energy per frame than its teacher for one person and 3.3times for 16, exceeding the corresponding speedups, and it processes four people for about the energy that its teacher spends on one. No baseline we evaluate is both more energy-efficient and more accurate.
