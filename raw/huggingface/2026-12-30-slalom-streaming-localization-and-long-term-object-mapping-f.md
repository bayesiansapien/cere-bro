---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.42257
url: https://huggingface.co/papers/2612.42257
arxiv_url: https://arxiv.org/abs/2612.42257
date: 2026-12-30
---

# SLALOM: Streaming Localization And Long-term Object Mapping from Video

Feed-forward 3D reconstruction models estimate camera motion and scene geometry from RGB video, but typically lack persistent representations of individual objects. We present SLALOM, a streaming RGB-only system for joint camera localization and persistent, metric-scale object mapping. At its core is a jointly trained multi-view transformer that predicts camera poses, amodal 3D cuboids, and semantic embeddings from short video windows. Local detections are integrated into a persistent object map, where repeated observations of the same objects introduce long-range constraints into an incremental camera-object factor graph. Joint optimization refines both camera trajectories and object geometry, allowing object mapping and localization to reinforce one another. On CA-1M, SLALOM achieves 20.7 AP15 and 14.2 AP25 for full-scene object mapping, outperforming MapDet3D, which achieves 16.5 AP15 and 10.6 AP25 and uses ground-truth camera poses. On ScanNetV2, SLALOM achieves an absolute trajectory error of 10.2 cm after Sim(3) alignment and 16.9 cm after scale-preserving SE(3) alignment, while simultaneously constructing a persistent object map. Ablations demonstrate that joint refinement and long-range object association improve both mapping and localization. Project page: https://fischer-tom.github.io/projects/slalom.
