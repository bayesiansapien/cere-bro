---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.34253
url: https://huggingface.co/papers/2612.34253
arxiv_url: https://arxiv.org/abs/2612.34253
date: 2026-12-23
---

# RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory

Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly excluding relevant evidence. Iterative retrieval also cannot reliably detect omissions when the retrieved context provides no indication that relevant evidence is missing. We introduce RepeatMem, an attachable retrieval module that materializes reusable, query-independent key-to-session access paths as sessions arrive. At inference time, RepeatMem generates a Boolean selection program based on the given query, derives scope conditions, expands candidates from constituent posting lists, and ranks them using logical distance and key specificity. The resulting scope-aware ranking is fused with the native agent-memory retrieval result. Experiments on three long-term memory benchmarks with three agent memory systems show that RepeatMem consistently improves retrieval accuracy and evidence coverage, as well as downstream answer quality, while remaining far more efficient than full-scan retrieval. Our code is available at this link: https://github.com/asmath472/RepeatMem.
