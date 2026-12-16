---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.16318
url: https://huggingface.co/papers/2612.16318
arxiv_url: https://arxiv.org/abs/2612.16318
date: 2026-12-15
---

# LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence

We introduce LingSante-3.1-flash, an open-weight mixture-of-experts model with 560B total parameters and 25B activated parameters per token, designed to strengthen medical reasoning and professional judgment while retaining general capabilities. We target healthcare workflows in which models must interpret evolving evidence, decide what to query, and act in the environment to deliver results. To support this setting, we use a multi-stage pipeline that progressively moves from knowledge acquisition to clinical decision execution: (1) pretraining on mixed medical and general corpora for a broad knowledge foundation, including a curated 2.4T-token medical corpus, (2) midtraining connects clinical evidence, diagnostic reasoning, and agent interaction through diagnostic paths, case reports, and tool-use trajectories, and (3) post-training turns medical reasoning, behavior alignment, and long-horizon interaction into verifiable tasks. LingSante-3.1-flash thus learns evidence-grounded judgment and state-dependent action rather than isolated capabilities. We then integrate capabilities from specialized reinforcement learning into a single model using multi-teacher on-policy distillation (MOPD), addressing both imbalances across tasks and conflicts in teacher supervision, and introduce exploratory MOPD (E-MOPD) to preserve valid student solutions that differ from teacher-preferred formulations. Across extensive evaluations, LingSante-3.1-flash shows strong performance on complex reasoning and agentic tasks in both medical and general domains. Model weights are available at https://huggingface.co/inclusionAI/LingSante-3.1-flash.
