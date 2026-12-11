---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14001
url: https://huggingface.co/papers/2612.14001
arxiv_url: https://arxiv.org/abs/2612.14001
date: 2026-12-10
---

# Rare but Sufficient: Extremely Sparse Native Supports in Frozen Vision Representations

Frozen vision foundation models provide dense representations for downstream segmentation, yet these representations are typically used in full. Random-subset analyses reveal diffuse redundancy but leave open whether rare native supports can sustain strong performance at extreme sparsity. We define a support as a fixed dataset-level subset of the original spatial feature maps, physically remove all other channels, discard the discovery model, and train a fresh decoder from scratch. We use coarse-to-fine backward search with fresh-decoder acceptance to identify candidate supports. On ACDC with frozen DINOv3 features, four of 384 native channels achieve a development Dice of 0.787, compared with 0.807 for the full representation. None of 512 uniformly sampled four-channel supports reaches this score. On unseen patients, the fixed support retains 95.2% of full-decoder Dice. Across ten additional discovery runs, independently selected supports contain five to eight channels, each retaining at least 95% of its corresponding full-decoder test Dice. Excluding the four primary support coordinates, a separate search recovers a 13-channel support with comparable performance, demonstrating non-uniqueness. The same qualitative sparse-support phenomenon recurs on COCO, ADE20K, M&Ms, MSD Liver, and G1020, spanning distinct anatomical targets, imaging settings, and visual domains, although sparsity varies across tasks. With a freshly trained decoder, the ACDC support also transfers directly to M&Ms. These results indicate that redundancy in frozen dense representations is highly structured: broadly distributed task information can coexist with rare, non-unique, highly capable native supports. Code will be released on GitHub after the review process.
