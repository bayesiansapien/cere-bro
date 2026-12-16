---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20787
url: https://huggingface.co/papers/2612.20787
arxiv_url: https://arxiv.org/abs/2612.20787
date: 2026-12-15
---

# Normal Is Relative: Time-Series Anomaly Detection as In-Context Comparison

Whether a stretch of a time series is anomalous depends on what is normal for the system that produced it. Detectors either fit to a system's normal data, which must be repeated for every system, or are pretrained and score a series with nothing marked as normal. We pose detection as a comparison instead. ICAD (In-Context Anomaly Detector) is a 2.7M-parameter transformer that reads a window next to a reference window of normal data from the same series and returns, for each point, the probability that it would be labelled anomalous. It is trained once, in 0.37 GPU-hours, on synthetic series from a prior that models both anomalies and how benchmarks label them. With one configuration frozen before evaluation, ICAD has the highest mean VUS-PR on four of five tracks of three public benchmarks (0.718 against 0.571 on TAB-U, 0.508 against 0.423 on mTSBench). On the fifth, where the normal data come from a separate recording and the tests are short, detectors trained per series are ahead. We trace this to the pipeline's assumption that the normal data and the test are one continuous recording, and derive two rules that need no retraining; on PATH, a dataset we had not used, they remove the same drop (0.463 to 0.632).
