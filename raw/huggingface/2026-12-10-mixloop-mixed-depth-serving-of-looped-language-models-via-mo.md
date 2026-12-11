---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.15467
url: https://huggingface.co/papers/2612.15467
arxiv_url: https://arxiv.org/abs/2612.15467
date: 2026-12-10
---

# MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design

Recurrent computation in latent space has emerged as an efficient and promising paradigm for solving complex and logic-intensive tasks. Recent looped architectures realize this paradigm by recurrently applying the same stack of Transformer layers before generating each token, decoupling the amount of computation from the number of parameters. We observe that varying recurrence depth offers a range of accuracy-latency trade-offs, creating an opportunity to accommodate requests with diverse compute budgets. Exploiting this flexibility requires improving both model quality at target recurrence depths and system efficiency when serving requests with heterogeneous compute budgets.
  This paper presents MixLoop, a system for mixed-depth serving of looped language models (LoopLMs) that efficiently serves requests with heterogeneous, user-specified compute budgets. At its core is a depth-specific low-rank adaptation scheme, which independently trains adapters for each target total recurrence depth on a shared recurrent backbone. We co-design a serving system around this adaptation scheme, adopting loop-level scheduling and a new depth-aware memory-management design. Our theoretical analysis establishes sufficient conditions for depth-specific adaptation to reduce cross-entropy at a fixed depth, accounting for approximation, optimization, and generalization errors. Our evaluation shows that MixLoop achieves up to 2.36x the throughput of prior approaches built on state-of-the-art serving systems, with lower latency when serving requests with heterogeneous compute budgets.
