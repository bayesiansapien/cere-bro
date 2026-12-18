---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.162683+05:30
arxiv_id: 2612.26861
url: https://huggingface.co/papers/2612.26861
arxiv_url: https://arxiv.org/abs/2612.26861
date: 2026-12-17
---

# WebSearchActions: Harnessing Site Search Endpoints for Agentic and Federated Search

LLM agents increasingly search on their own while they solve a task, which is known as agentic search. They usually query one general web search engine, although many websites run their own search, which reaches pages that the general engine misses. We propose to use these site search engines for federated search over the open web and to find them through SearchAction markup from schema.org, with which a website declares a URL template for its own search. To the best of our knowledge, we are the first to use this markup as a source of search endpoints for federated search. As a first step, we build WebSearchActions from the latest Web Data Commons release (2024), a registry of 7,941,993 declared endpoints on 6,713,767 domains, and we test and describe with an LLM a core of 130,484 sites with a working endpoint. Web search misses much of their content: on average, 64% of a site's own top-10 search results are missing from Brave web search restricted to that site. We also release a benchmark for site selection, the federated-search task of choosing the right site for an information need, with 586 queries and validated LLM relevance labels. On it, an LLM reranker reaches an nDCG@10 of 0.669, while the word-matching baseline BM25 reaches only 0.276.
