---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10884
url: https://huggingface.co/papers/2612.10884
arxiv_url: https://arxiv.org/abs/2612.10884
date: 2026-12-08
---

# DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?

We present a large-scale study of agentic memory on DejaVuBench, our new benchmark of six ultra-long-horizon task suites spanning data science, financial and API workflows, operational ticketing, algorithmic optimization, and software engineering. We evaluate two forms of experience transfer: continual learning across streams of related tasks that process 6--35M new tokens per run (far exceeding a 1M-token context window), with mid-stream policy changes and irrelevant interruptions; and self-improvement through repeated attempts at the same task. We compare in-context learning against external memory systems across nine frontier and open-weight models. Our findings are sobering. The memory mechanisms that we evaluated are unreliable for long-running task streams: success rates vary widely across seeds, as differences in retained lessons lead to persistent performance gaps across runs. External memory reduces exploration cost but does not consistently improve task success. And memory-based self-improvement is not guaranteed: retaining experience does not consistently outperform independent sampling, and its benefits depend on model capability and on the detail and frequency of verifier feedback.
