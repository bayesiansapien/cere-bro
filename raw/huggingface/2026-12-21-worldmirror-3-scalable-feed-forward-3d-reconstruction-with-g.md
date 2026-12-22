---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.30758
url: https://huggingface.co/papers/2612.30758
arxiv_url: https://arxiv.org/abs/2612.30758
date: 2026-12-21
---

# WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention

Feed-forward reconstruction models such as VGGT perform well on small- and medium-scale scenes but degrade in both accuracy and efficiency on large-scale scenes, largely due to the use of global attention, whose cost grows quadratically with the number of views. We present WorldMirror 3, a feed-forward model that remains accurate, generalizable, and efficient from small to large scenes with thousands of views. Our key insight is to allocate attention according to how geometry emerges across network layers. We use lightweight register attention in early layers where exchanging coarse context suffices, retain global attention in intermediate layers to establish cross-view correspondences, and introduce geometry-aware sparse attention in deeper layers: guided by intermediate camera and depth predictions, patch tokens are lifted into a shared 3D space and attend to local 3D neighbors across views, making patch-to-patch attention linear in the number of views. This design substantially cuts memory and compute without losing accuracy, enabling training with higher-resolution images and more views per scene under the same budget. We further leverage unlabeled internet videos via asymmetric-context self-distillation for stronger generalization. WorldMirror 3 achieves state-of-the-art results across static and dynamic scenes, varied resolutions, and zero-shot 360^circ panoramas. On SpatialBench, it reduces large-scale trajectory error by 41.6% and medium-scale depth AbsRel by 50.4% while improving pose AUC@30^circ by 17.9% over VGGT, and runs 4.5times faster at 600 frames while scaling to 2,000+ frames on one GPU where VGGT runs out of memory.
