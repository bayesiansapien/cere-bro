---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00868
url: https://huggingface.co/papers/2612.00868
arxiv_url: https://arxiv.org/abs/2612.00868
date: 2026-12-02
---

# Instinct-Reranker: From Ranking to Decisions in Retrieval

Retrieval systems and agents use reranker scores not only to order candidates but as decisions: which documents to keep, and whether any is relevant. Current models trade one use for the other: rerankers order well but decide poorly at one threshold, and a dedicated decision model decides well but ranks worse. Instinct-Reranker (0.8B, 2B, and 4B) judges each candidate on its own under a task instruction and returns P(yes) in one forward pass, trained so that its score level stays stable across retrains. As rankers, our models match or outperform open rerankers of their size on most of nine benchmark families. As decision models, our 4B model outperforms open rerankers and matches or outperforms frontier decision models on tasks such as answer triggering, budget constraints, and decisions across broad retrieval tasks, while ranking at least as well. We release all three models on Hugging Face.
