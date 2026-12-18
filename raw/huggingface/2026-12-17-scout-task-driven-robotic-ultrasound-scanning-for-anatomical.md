---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.160477+05:30
arxiv_id: 2612.25719
url: https://huggingface.co/papers/2612.25719
arxiv_url: https://arxiv.org/abs/2612.25719
date: 2026-12-17
---

# SCOUT: Task-Driven Robotic Ultrasound Scanning for Anatomical Target Localization

A robot localizing a lumbar vertebra under a limited acquisition budget must choose each probe motion before it can see the candidate images. A clear view may repeat a boundary already observed and do little to reduce localization error. We introduce Sequential Cross-modal Observation for Ultrasound Targeting (SCOUT), which uses a fixed localizer to estimate an L4 reference point from tracked ultrasound images. Offline, we replay alternative next views from dense scans and label each by the signed reduction in error from the same starting estimate. A geometric scorer learns to rank motions before acquisition from pose history, candidate pose and slice overlap. In internal cross-fitting over 12 simulated lumbar anatomies, replacing contrast supervision with gain supervision reduced mean error at a six-observation budget from 43.39 to 40.20 mm, while atlas guidance achieved 37.38 mm. In online simulation at 12 shared starting poses across three of these anatomies, mean errors were 37.07 mm for SCOUT, 46.30 mm for random scanning and 41.77 mm for atlas guidance. These results support gain supervision for coarse localization and show that its advantage over a spatial prior depends on the evaluation protocol.
