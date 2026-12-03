---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.02438
url: https://huggingface.co/papers/2612.02438
arxiv_url: https://arxiv.org/abs/2612.02438
date: 2026-12-02
---

# SniffQA: Smelling and Reasoning about Hidden Sources in Odor Mixtures

Smell often reveals what sight misses, such as fruit sealed in a bag, and electronic noses (e-noses) now let machines record odors. However, olfactory reasoning lacks benchmarks: existing olfaction datasets focus on odor classification or retrieval, and multimodal benchmarks omit olfaction. To this end, we introduce SniffQA, to our knowledge the first benchmark for vision-olfaction-language (VOL) question answering, with 30K questions across 16 tasks on 4,596 images, each assigned real e-nose recordings of 111 food-odor mixtures. We fix the smell of each image before writing its questions, which controls which sources are hidden and makes both vision and olfaction necessary. We further provide challenging evaluation settings, including held-out mixtures and a corruption set (e.g., darkness, haze, and occlusion), with human review and refinement. Based on SniffQA, we propose a novel bio-inspired approach, SniffTrace, for the perception bottleneck: existing e-nose encoders identify the exact odorants of fewer than 7% of sniffs from unseen mixtures. It builds on a key observation: the odorants of an ambiguous sniff can be inferred from the other sniffs of its food batch. Odor Belief Field (OBF) first pools unlabeled sniffs that share an odorant set with a hierarchical Dirichlet model and identifies each group from its images; a familiarity gate separates known from new batches, and an associative context captures cross-batch relations. Cortical Olfactory Reasoning (COR) then answers from the odor belief, its uncertainty, and the image. Extensive experiments show that SniffTrace achieves 86.3% accuracy with Qwen3.5-4B, 12.1 points above the best per-question model, and 76.0% on unseen mixtures, 15.2 points above the strongest baseline. Project page: https://empactlab.github.io/SniffQA/
