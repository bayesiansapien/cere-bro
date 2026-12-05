---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.03383
url: https://huggingface.co/papers/2612.03383
arxiv_url: https://arxiv.org/abs/2612.03383
date: 2026-12-04
---

# D^2RO: Local-Global Dual-Relation Reading Order Prediction in End-to-End Document Layout Analysis

End-to-end document layout analysis jointly performs element localization and reading-order prediction (ROP) within a single forward pass and has attracted attention for its simplicity and efficiency. ROP, as a critical subtask, arranges layout elements into an intended sequence with human reading conventions. Existing methods model it in a single flat manner -- as one global permutation, or as a single global relative relation over all element pairs -- collapsing order evidence of different scopes onto one plane. However, reading order is not a single flat relation but a structured one spanning different scopes and semantic levels. We therefore rethink reading-order formulation in end-to-end layout analysis and characterize it hierarchically with two relations -- a local direct-successor and a global relative relation -- capturing local step-by-step continuity and global overall ordering, and thread this local-global dual-relation principle through task formulation, model architecture, and decoding. Building on this, we propose D^2RO, a hierarchical dual-relation framework on a purely visual, query-based analyzer: it jointly predicts both relations from shared element queries and coordinates local paths with global order via a Successor-to-Relative (S2R) module, while a four-point box supports relation reasoning under real-world distortions. Across one original and five real-world scenarios, three difficulty levels, and four recognition backends, D^2RO consistently attains the lowest reading-order Edit Distance, with its advantage widening as complexity grows -- the Edit Distance reduction over the prior best method rising from 18.99% on Easy to 41.38% on Hard; it also adapts to diverse recognition models and improves their parsing performance.
