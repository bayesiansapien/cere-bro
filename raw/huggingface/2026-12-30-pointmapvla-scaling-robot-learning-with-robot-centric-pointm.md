---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.43639
url: https://huggingface.co/papers/2612.43639
arxiv_url: https://arxiv.org/abs/2612.43639
date: 2026-12-30
---

# PointmapVLA: Scaling Robot Learning with Robot-Centric Pointmaps

Vision-language-action models (VLAs) often struggle with precise manipulation because image observations do not directly provide the metric 3D geometry of the physical environment. We introduce PointmapVLA, the first VLA pretrained at scale with robot-centric pointmaps for joint 3D spatial understanding and robot control. Because pretrained VLM backbones lack a prior for interpreting pointmaps, we jointly pretrain on pointmap-augmented robot demonstrations and 3D spatial VQA, supervising 3D grounding, metric localization, and spatial relation reasoning alongside action prediction. To support this pretraining, we construct a pointmap-paired corpus of 210.3K robot demonstrations and 10.7M 3D spatial VQA examples. PointmapVLA achieves 99.0% on LIBERO, 92.4% on LIBERO-Plus, and 78.2% on RoboCasa, outperforming recent state-of-the-art VLAs and WAMs on LIBERO-Plus and RoboCasa. In real-world manipulation, it outperforms all compared baselines on every task, including under unseen target heights, lighting, and camera viewpoints. Project page: https://godnpeter.github.io/PointmapVLA-projectpage/
