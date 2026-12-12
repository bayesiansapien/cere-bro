---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16321
url: https://huggingface.co/papers/2612.16321
arxiv_url: https://arxiv.org/abs/2612.16321
date: 2026-12-11
---

# JoyAI-Retail-VL: E-Commerce Native Multimodal Foundation Models

Multimodal large language models are core infrastructure for online retail, powering visual search, shopping assistance, content moderation, and quality inspection. Real-world e-commerce requires both strong general capabilities for noisy open-world scenes and deep domain expertise for shoppers, merchants, and platforms, yet strict latency and cost constraints make hundred-billion-parameter models impractical at scale. We introduce JoyAI-Retail-VL, a retail multimodal model family balancing domain mastery, general capability, and efficiency: a flagship 27B Dense, an efficient 35B-A3B MoE, and a compact 4B Dense model for low-latency, high-concurrency serving. We build JoyAI-Retail-VL across data, training, and infrastructure. For data, we cover heterogeneous scenarios via a three-level capability-to-task hierarchy, curated and validated proprietary e-commerce data, and realistic noise augmentation. For training, to tackle imbalanced task difficulty and cross-business consolidation conflicts, we design a progressive recipe of domain-adaptive mid-training, iterative supervised fine-tuning, reinforcement learning, and multi-business on-policy distillation to incorporate new capabilities while preserving existing ones. For infrastructure, we boost multimodal training throughput via asynchronous workload decoupling and dynamic sequence packing while adapting to domestic AI accelerators. On our in-house e-commerce benchmark, JoyAI-Retail-VLBench (11 categories, 59 test sets, 13,109 questions), JoyAI-Retail-VL-27B ranks first overall in both thinking and non-thinking modes. All three sizes outperform size-matched open-weight baselines on general benchmarks and downstream e-commerce fine-tuning tasks. JoyAI-Retail-VL is deployed across tens of business units and hundreds of teams, handling billions of requests on its shared serving platform.
