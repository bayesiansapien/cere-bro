---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2609.35806
url: https://huggingface.co/papers/2609.35806
arxiv_url: https://arxiv.org/abs/2609.35806
date: 2026-12-30
---

# From Lexical Baselines to Agentic Retrieval-Augmented Generation: Structured Skill and Responsibility-Level Extraction with the SFIA Framework

Automated skill extraction underpins workforce planning, yet most systems represent skills as flat labels with no notion of the responsibility level at which a skill is practiced. The Skills Framework for the Information Age (SFIA) captures exactly this dimension, defining 147 professional skills across seven responsibility levels, but no automated LLM-based extraction targeting SFIA has been reported. We formalize the task as structured prediction of (skill, level) pairs from free text and ask how accurately text maps onto SFIA's closed vocabulary, which strategies reliably predict the level, and whether agentic designs improve on simpler retrieval and prompting. We evaluate five strategies (a lexical baseline, dense retrieval with LLM reranking, a zero-shot schema-constrained LLM, single-agent agentic RAG, and a three-agent retriever-matcher-verifier crew) against expert-mapped European ICT role profiles, using an SFIA 9 corpus built by a fully automated agentic pipeline that we release. Retrieval-based matching identifies the most skills while generative strategies are markedly more precise; only strategies that assign the level as an explicit decision predict it reliably, with similarity-based selection more than twice as inaccurate; and the crew doubles latency without improving accuracy. These results provide the first reproducible baseline for level-aware skill extraction against SFIA.
