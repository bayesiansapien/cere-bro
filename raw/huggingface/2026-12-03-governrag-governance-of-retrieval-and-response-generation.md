---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.128807+00:00
arxiv_id: 2612.02208
url: https://huggingface.co/papers/2612.02208
arxiv_url: https://arxiv.org/abs/2612.02208
date: 2026-12-03
---

# GovernRAG: Governance of Retrieval and Response Generation

Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieval, document versioning, evidence tracking, grounding checks, and abstention address individual failure modes, but do not jointly preserve the scope of a human deployment approval as sources and their derived indexes change. GovernRAG introduces a governance layer with two contracts. The Knowledge-Scope Contract records an immutable deployment snapshot of approved document and chunk identifiers, source-file hashes, logical index manifests, and retrieval settings. Dense and sparse retrieval are restricted to this snapshot before evidence reaches the reranker or language model. A source or index mismatch marks the contract stale and blocks inference until human reapproval. The Grounding Contract assesses evidence sufficiency, checks claims against retrieved context, allows one repair attempt, and otherwise abstains. We evaluated GovernRAG in a pilot comprising a ten-query poisoned-knowledge experiment and forty live requests across four retrieval configurations. Each unrestricted configuration (dense and hybrid) returned 9 out-of-scope chunks among 50 retrieved results and crossed the approved boundary in 6 of 10 live queries. No out-of-scope chunks were observed for human-scoped retrieval or GovernRAG. GovernRAG detected all five simulated fingerprint mutations. The heuristic verifier abstained on 4 of 8 answerable queries, reducing task success to 50.0%. The pilot supports the feasibility of approval-bound retrieval governance and identifies verifier quality as the main practical limitation.
