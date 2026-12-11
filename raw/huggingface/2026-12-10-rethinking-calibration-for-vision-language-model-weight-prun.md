---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.15336
url: https://huggingface.co/papers/2612.15336
arxiv_url: https://arxiv.org/abs/2612.15336
date: 2026-12-10
---

# Rethinking Calibration for Vision-Language Model Weight Pruning: Source Selection, Stream Design, and Module-Specific Sensitivity

Weight pruning provides an effective means of deploying vision-language models (VLMs) under resource constraints. However, existing methods typically rely on a fixed calibration dataset and a shared multimodal forward stream across heterogeneous modules, leaving the optimization potential of calibration data largely unexplored. In this work, we present the first systematic study of this overlooked design space and explore two fundamental questions: what calibration data should be used, and how should it be used across heterogeneous VLM modules? Specifically, across five VLM backbones spanning frozen and multimodally adapted language models, representative pruning families, and four evaluation benchmarks, we establish three key findings. First, task matching is an unreliable calibration-source heuristic. Input-representation proximity to the evaluation data does not predict post-pruning activation fidelity. Second, joint and factorized calibration are not interchangeable. A shared multimodal stream favors visual-token fidelity at the expense of textual representations, and the preferred stream is governed by whether the language model underwent multimodal adaptation during training. Third, factorization exposes asymmetric source requirements across modules that source diversity alone cannot explain. The vision encoder remains broadly robust across natural-image sources and visual domain shifts, whereas the language model degrades with generic web text and benefits from text that preserves visually grounded linguistic structure. Overall, our study reframes calibration from a fixed procedural step into a practical optimization dimension for VLM pruning, revealing cross-modal heterogeneity as a key to unlocking the performance potential of model compression.
