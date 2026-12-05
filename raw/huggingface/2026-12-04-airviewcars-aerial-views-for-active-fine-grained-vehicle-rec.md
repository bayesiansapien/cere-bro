---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05439
url: https://huggingface.co/papers/2612.05439
arxiv_url: https://arxiv.org/abs/2612.05439
date: 2026-12-04
---

# AirViewCars: Aerial Views for Active Fine-Grained Vehicle Recognition

Fine-grained vehicle recognition has largely been studied from ground-level views, while vision systems for future three-dimensional traffic will need to recognize vehicles from a wider range of viewpoints. From the air, the visible parts, projected shape, and scale of fine details change, so cues that distinguish models on the ground may no longer be reliable. To study this shift, we introduce \datasetname, a multi-view dataset of parked ground vehicles photographed by a drone at varying elevation angles and flight altitudes. It provides vehicle crops with brand and model labels and links views of the same car to vehicle-relative camera positions. Spatial maps of recognition accuracy show that informative viewing regions can differ even between models of the same brand. This motivates a reinforcement learning framework for active recognition on recorded views. In replay, a shared recognizer combines the acquired images, and a policy uses its predictions and the supplied camera positions to select a viewpoint before its image is revealed. We evaluate accuracy as a function of view count and estimated acquisition time, including travel and capture. Learned selection improves accuracy over random acquisition, especially when only a few views are available. Brand-specific adaptation further improves recognition as observations accumulate. The dataset, analysis, and framework provide a basis for studying how drones can gather discriminative aerial evidence within a limited observation budget.
