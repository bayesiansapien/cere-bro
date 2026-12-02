---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.650016+00:00
arxiv_id: 2611.38972
url: https://huggingface.co/papers/2611.38972
arxiv_url: https://arxiv.org/abs/2611.38972
date: 2026-12-01
---

# Beyond Task Success: A Tool-Use Agent Efficiency Benchmark

An agent auditing an expense claim can inspect several receipts together or repeatedly alternate between reading evidence and performing calculations. Both approaches may reach the correct decision while revealing different ways of organizing external work. Understanding tool agents requires relating these behaviors to what their interactions accomplish. We introduce TAE-Bench, a multimodal benchmark with 191 tasks for evaluating final correctness alongside evidence acquisition in long-horizon tasks. Models operate through a shared base harness and tool environment, controlling variation across agent frameworks. Each task has an evidence graph linking facts, intermediate results, and required states, with executable predicates recognizing evidence across alternative tool sequences. Our evaluation of 27 frontier models separates capability, family-associated tool preferences, and execution organization. Models from the same company use more similar tool combinations on jointly solved tasks, while variants within a family can organize calls very differently. Higher-performing variants usually reduce calls and unmatched intermediate work without adopting a universal batching strategy. TAE-Bench reveals how models acquire evidence and sustain external action beyond final success, supporting further study of tool choice, operation scope, and feedback organization. Constructing TAE-Bench cost approximately USD 12,000, covering task design, evidence-graph annotation, and evaluation. The benchmark tasks and execution environment are publicly available. Code: https://github.com/SeerRay-Lab/TAE-Bench
