---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.123690+00:00
arxiv_id: 2612.00589
url: https://huggingface.co/papers/2612.00589
arxiv_url: https://arxiv.org/abs/2612.00589
date: 2026-12-03
---

# VERVE: Verified Visual Search

Recent visual search methods improve perception in high-resolution images, but these gains can come at a cost: reduced ability to recognize when no target satisfies the query (hallucination). We introduce Verified Visual Search (VERVE), a framework for measuring and mitigating this perception-hallucination trade-off. Our VERVE-MCQ benchmark pairs positive visual search queries with minimally edited negative counterparts for which no matching target exists, testing both target identification and query verification. We find that state-of-the-art visual search methods surprisingly underperform their own base models on VERVE-MCQ. To diagnose the root cause, VERVE-Binary simplifies the queries into a yes/no task. Yet the failure persists for open methods, indicating a broader loss of discriminativeness. To tackle this, we propose VERVE-Train, a GRPO-based method that trains models to verify rather than assume target existence, adding negative queries (plain mode) and further on-policy self-verification rewards (OPSV mode). Notably, our trained Qwen3.5-9B surpasses Gemini-3.7-Flash by 13.8% on VERVE-MCQ. Crucially, VERVE-Train effectively reduces hallucinations across six benchmarks and remains competitive on eight perception benchmarks. Furthermore, these improvements broadly extend to seven external benchmarks across tasks, domains, and modalities. Code and data are available at our project page: https://sean-xr.github.io/verve_project/.
