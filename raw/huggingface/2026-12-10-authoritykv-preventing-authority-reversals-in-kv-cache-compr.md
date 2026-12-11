---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14376
url: https://huggingface.co/papers/2612.14376
arxiv_url: https://arxiv.org/abs/2612.14376
date: 2026-12-10
---

# AuthorityKV: Preventing Authority Reversals in KV-Cache Compression

KV-cache compression keeps the prompt tokens a scorer finds most recent or most salient and evicts the rest. But a prompt is not a flat list of tokens: system and developer instructions must override conflicting text from users, tools, and retrieved documents. We show that compression can silently break this order. In a compression-induced authority reversal, a model that follows the governing instruction with its full cache follows the conflicting, lower-authority instruction once the cache is compressed. Across three instruction-tuned models, three widely used compressors reverse 2,055 of 7,200 decisions that the uncompressed models get right. AuthorityKV is a training-free rule that plugs into any score-based compressor at an unchanged budget: protected spans are kept first, demoted spans are evicted first, and the original scorer ranks everything in between. With only the chat roles and source provenance an orchestrator already holds, it removes 91% of the reversals; with a sentence-level injection detector and no annotation, 97%; with annotated span boundaries, all of them. The same rule raises system-prompt compliance on System-IFEval and stops injected instructions on LongBench while keeping the answer in the cache. Results hold on a 14B model and under two tie-breaking rules.
