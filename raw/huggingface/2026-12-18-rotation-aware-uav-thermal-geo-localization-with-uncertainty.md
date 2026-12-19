---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.23820
url: https://huggingface.co/papers/2612.23820
arxiv_url: https://arxiv.org/abs/2612.23820
date: 2026-12-18
---

# Rotation-Aware UAV Thermal Geo-localization with Uncertainty-Guided Heading Search

Thermal geo-localization enables Unmanned Aerial Vehicles (UAVs) to navigate without a Global Navigation Satellite System (GNSS) during daytime and nighttime. Matching thermal images to a satellite crop requires heading pre-alignment and failure detection. We present RotSTHN, a rotation-aware deep homography estimator whose architecture tolerates heading errors on low-contrast, textureless terrain far beyond those covered by existing methods. We further introduce Rotation-Aware Test-Time Augmentation (RotTTA), which extends this tolerance to arbitrary headings: we define multiple candidate headings, rotate the satellite crop to each of them, keep the least uncertain match, and calibrate the rejection threshold in a data-driven manner. For failure detection, the same uncertainty rejects unreliable matches, and a χ^2 test against a Kalman filter's prediction removes the remaining outliers. In replays of nine recorded flights with two different thermal cameras, during the day and at night, accepted matches have a mean error of 5.7-27.4m. When heading errors up to pm180^circ and odometry drift up to 3% are injected on four of them, and each estimate determines where the next match searches, the system localizes reliably without losing track. Under these challenging conditions, it achieves a 51--93% lower mean error than the state-of-the-art solution at pm180^circ.
