---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.048595+00:00
arxiv_id: 2612.06960
url: https://huggingface.co/papers/2612.06960
arxiv_url: https://arxiv.org/abs/2612.06960
date: 2026-12-07
---

# Motion-Language Alignment Without Paired Motion-Text Supervision

Learning motion--language embeddings typically requires costly paired annotations that limit scalability and generalization. We propose a method that transfers knowledge from a frozen video--language model through automatically constructed motion--video pairs, without paired motion--text annotations. Our Kinematic-to-Language Grounding (KLG) complements this transfer with supervision derived from skeletal kinematics. KLG aligns fundamental motion components with language-defined semantic axes and improves the grounding of body-related spatial attributes beyond video-mediated transfer alone. A unified skeletal representation enables joint training on heterogeneous 2D and 3D motion datasets. Without motion--text annotations, our method outperforms supervised models across three zero-shot retrieval and emotion classification benchmarks. Our method fine-tuned with only 5% of HumanML3D motion--text pairs further surpasses several fully supervised models on selected in-domain retrieval metrics. Our code and pretrained models will be made publicly available.
