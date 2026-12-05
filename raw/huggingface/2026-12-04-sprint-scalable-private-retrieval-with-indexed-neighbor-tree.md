---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.04567
url: https://huggingface.co/papers/2612.04567
arxiv_url: https://arxiv.org/abs/2612.04567
date: 2026-12-04
---

# SPRINT: Scalable Private Retrieval with Indexed Neighbor Trees

Vector search is a core operation in systems for recommendation and retrieval-augmented generation, but query embeddings can reveal sensitive information. Private vector search must hide not only the query itself but also the data-dependent search path, while keeping retrieval accurate and affordable at scale. Existing private vector search methods either incur high server-side computation, require many rounds of client-server interaction, or suffer from poor retrieval quality. We present SPRINT, a private-search framework that treats search as a sequence of fixed-size retrieval steps: the server privately returns candidates, while the client scores them and chooses what to explore next. This separation lets the client make query-dependent search decisions without exposing them to the server. SPRINT realizes this design with a balanced hierarchy whose levels can be retrieved independently using private information retrieval (PIR), with sibling vectors packed to reduce PIR work. The hierarchy supports progressive results and a tunable logarithmic number of rounds, while total server-side computation is sublinear in the database size, without an additional multiplicative dependence on the number of rounds. SPRINT also shares retrieved candidates across a batch of queries, reducing amortized server computation. Experiments on real-world datasets show significantly improved accuracy-efficiency trade-offs over existing methods and substantial benefits from batched query processing.
