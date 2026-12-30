---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.40160
url: https://huggingface.co/papers/2612.40160
arxiv_url: https://arxiv.org/abs/2612.40160
date: 2026-12-28
---

# Product Error Networks: A Deep Learning Framework for Probabilistic Bias Correction of Radar Rainfall Errors across CONUS

Ground radar networks supply near-real-time precipitation observations over large areas, providing essential decision support to transportation managers, aviators, hydrologists, and meteorologists across the contiguous United States (CONUS). For practical reasons, raw radar observations are processed into gridded datasets that enable additional applications to hydrologic modeling, water balance studies, and forecast validation. However, these products are known to degrade substantially in regions with coverage gaps and complex mountainous terrain, including large swaths of California and the Pacific Northwest. While machine learning methods have been proposed for deterministic bias correction, prior studies have been limited to regional or local scales and focus on daily rather than hourly precipitation. In practice, stakeholders need hourly estimates of both product bias and uncertainty across the U.S. to make informed decisions and support probabilistic modeling applications. To address this gap, we propose a deep learning framework that generates probabilistic bias corrections of the Multi-Radar Multi-Sensor (MRMS) radar QPE across CONUS at hourly-to-daily timescales. Our proposed product error networks learn to correct diverse and event-specific error sources (overshooting, beam blockage, radar outages) by mapping from auxiliary variables to surface observations. Evaluated during 2025 (a full year of test data), our method enhances both deterministic and probabilistic MRMS skill in the West---reducing hourly mean absolute error by 23.2% while improving probability score by 21.4% compared to established probabilistic models. Our results demonstrate that product error networks enhance the real-world utility of gridded radar rainfall products by correcting systematic biases and generating high-resolution uncertainty estimates, information which is currently unavailable in operations.
