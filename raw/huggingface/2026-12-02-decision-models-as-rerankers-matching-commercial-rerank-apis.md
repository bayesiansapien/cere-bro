---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.35121
url: https://huggingface.co/papers/2611.35121
arxiv_url: https://arxiv.org/abs/2611.35121
date: 2026-12-02
---

# Decision Models as Rerankers: Matching Commercial Rerank APIs at a Fraction of the Cost

Chatbots and AI agents often answer from the few passages that a search puts on top, so the order of the search results decides what they can use. Rerankers set this order. Decision models are AI models built for one type of task: given a question about some input, they answer yes or no, pick one of several options or give a score, with a probability for each answer. Because they write no text, they are fast and cheap, typically \0.01 to 0.10 per million input tokens. This makes them suitable for reranking. This paper tests two variants, one yes/no question per passage or one multiple-choice question per query with the candidates as options. It compares 22 such setups, built on 19 decision models from 12 vendors, with nine dedicated rerankers on 35 test sets from four benchmarks. The best decision models, Perplexity Decider v1.2 and v1.3, score as well as the best commercial rerankers tested, at 20 to 45% of their cost. Averaged over six families of test sets, Perplexity v1.2 with one question per passage reaches an nDCG@10 of 0.540 (ranking quality, 0 to 1), as do Voyage Rerank 3 and Cohere Rerank 4 Pro. Decision models lead on reasoning-heavy queries, where 17 of the 22 setups score above the best dedicated reranker. On BEIR, dedicated rerankers lead by 0.02. Three findings matter in practice. First, with multiple choice, some models score lower when the candidates arrive shuffled, so the candidates should keep the first-stage order. Second, a high position on a public leaderboard gives no assurance. With multiple choice, the top decision model of the Artificial Analysis Decision Index on 13 November 2026 is the weakest reranker of 14 indexed models, but third per passage. Third, some providers refuse or block queries. Google's content filter blocks 6.8% of all queries to Gemini Decision 1, and GPT-6 Luna refuses 2.4%.
