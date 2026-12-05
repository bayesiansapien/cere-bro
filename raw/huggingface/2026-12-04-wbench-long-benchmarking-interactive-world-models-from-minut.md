---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05396
url: https://huggingface.co/papers/2612.05396
arxiv_url: https://arxiv.org/abs/2612.05396
date: 2026-12-04
---

# WBench-Long: Benchmarking Interactive World Models from Minute to Hour

Interactive world models must follow navigation commands and preserve spatial memory over long interactions. Existing benchmarks rarely evaluate interactions beyond several minutes. We introduce WBench-Long, a benchmark of 840 first-person navigation sessions across 120 environments, with durations from one minute to one hour. Our evaluation uses shared equal-duration inverse-action scripts, local motion estimation to limit accumulated pose estimation drift, and gated revisit verification to exclude stationary or collapsed rollouts. We validate the metrics through controlled failure tests and human studies. Evaluation of 17 open-weight models reveals three failure modes missed by short-session benchmarks. Nearly half reach their native generation limits within minutes and rarely recover earlier places after restarts. Of the 9 models that generate continuously for an hour, 6 show a statistically significant rise in rotation error on identical commands. Optical flow confirms a loss of turn direction in 3 of these models. Revisit success also declines with the interval between visits across all architectures. Even the strongest model passes 82.52% of revisits within 2 minutes but only 19.39% beyond 10 minutes. Sustained control and spatial memory remain open challenges for hour-long interactive world modeling.
