---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.16782
url: https://huggingface.co/papers/2612.16782
arxiv_url: https://arxiv.org/abs/2612.16782
date: 2026-12-15
---

# Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views

Reconstructing a complete 3D scene from images requires recovering what is visible and inferring what is not. Feed-forward reconstructors recover visible parts but leave holes, whereas image-to-3D generators can infer missing geometry but mostly target single objects in single images. We bridge the two with Grog3D, which grounds a 3D generator in the points predicted by a feed-forward reconstructor, turning one or more unposed images into a complete, textured scene mesh. We build on voxel-based generation, introducing a point-to-voxel encoder that aggregates fine geometric details from the points in a voxel, at a cost linear in the number of voxels. We correct the generator's object-centric bias through reconstructor-aligned data preparation while training, eliminating the need for inference-time heuristics, and also improving generalizability. Trained only on synthetic data, Grog3D generalizes to real indoor and outdoor captures, achieving the best F1 on SCRREAM, ScanNet++, and Tanks & Temples in sparse multi-view reconstruction. Project page: https://chinmay0301.github.io/grog3d
