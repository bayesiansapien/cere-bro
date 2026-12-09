---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2611.35666
url: https://huggingface.co/papers/2611.35666
arxiv_url: https://arxiv.org/abs/2611.35666
date: 2026-12-08
---

# How Should We Rerank Multi-Constraint Video Search? Whole-Query Judgments, Frames, and Their Cost

Video search often ranks videos by a short description that a vision-language model writes before any query arrives, and that description can omit what separates a full match from a near miss. This paper investigates whether splitting the query helps, or whether the system needs richer evidence. We build 722 LLM-written, human-checked queries over 8,603 videos, with static visual constraints and hard-negative near misses, and test both options. The results show that splitting does not help search: per-constraint search loses to one whole-query search; on its top descriptions one LLM judgment of the whole query outperforms our per-constraint grading by about 0.10 nDCG@10, while the two perform comparably on frames. The best-performing of three 2B cross-encoders, which also read the whole query, recovers about three quarters of the LLM's gain over whole-query search and outperforms our per-constraint grading. Richer visual evidence does help: reranking the description reranker's top ten on video frames adds 0.08 nDCG@10 but needs nearly 9times its input tokens, and a human check agrees with it on cases where the two rerankers disagree. Longer descriptions recover two thirds of this gain at a fraction of the cost, while reranking only close calls on frames cuts input tokens by a fifth to a third. We release the dataset and code.
