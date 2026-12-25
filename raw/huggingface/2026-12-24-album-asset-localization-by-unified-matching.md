---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.39740
url: https://huggingface.co/papers/2612.39740
arxiv_url: https://arxiv.org/abs/2612.39740
date: 2026-12-24
---

# ALBUM: Asset Localization By Unified Matching

We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a shared instance representation for asset retrieval and layout estimation. It matches this representation with candidate references to select an asset, then uses the selected asset's canonical references to estimate its layout. Inference requires no per-scene optimization, and scene and asset features can be reused across queries. This reference-based design allows users to replace the asset library at inference time without fine-tuning the model. To train the model, we augment existing datasets with 6,961 curated textured assets and 100K constructed scene layouts. On ALBUM-Bench, our method improves exact-asset recognition over retrieval baselines and layout accuracy over generative and pose-estimation baselines. On Scan2CAD, given ground-truth point prompts and scene-specific CAD candidates, our model achieves 42.7\% class-averaged and 48.4\% instance-averaged alignment accuracy. Qualitative results on Replica, 3D-FRONT, and ScanNet++ further demonstrate generalization to unseen scenes and assets with user-provided libraries. Project page: https://gaohchen.github.io/ALBUM
