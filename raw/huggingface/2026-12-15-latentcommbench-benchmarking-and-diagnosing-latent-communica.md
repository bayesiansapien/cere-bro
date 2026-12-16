---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.03355
url: https://huggingface.co/papers/2612.03355
arxiv_url: https://arxiv.org/abs/2612.03355
date: 2026-12-15
---

# LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

While latent communication allows agents built on large language models to exchange hidden states or key-value caches instead of decoded text, its advantage over single-model inference and text communication remains unclear. Although existing studies report accuracy gains and speedups, these gains are difficult to interpret, primarily because the evaluations lack consistent reference baselines, unified cost accounting, and causal attribution of message content. In this study, we introduce LatentCommBench, an evaluation benchmark with targeted mechanism analyses that compares seven representative training-free and learned latent communication methods. Experiments are conducted in two distinct settings: shared-input collaboration and private-evidence transfer. Specifically, we report task performance together with end-to-end latency and communication payload, thereby placing accuracy and efficiency under a unified accounting. Under these controlled comparisons, no latent method surpasses the single-model or text-based baselines in average score in either setting, and the top-performing learned interface trails text communication between the same agents by 11.81 points while transmitting approximately 12,700 times its payload. Furthermore, targeted mechanism analyses identify four factors that partially explain these shortfalls, i.e., receivers that largely ignore sample-specific message content, contextual contamination from transferred caches, numerical fragility of continuous recursion, and a low signal-to-noise ratio of the transmitted evidence. These findings call for text-anchored and causally verified evaluation of latent communication in scenarios where multi-agent collaboration is itself beneficial, and provide guidance for designing future latent channels.
