---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.16826
url: https://huggingface.co/papers/2612.16826
arxiv_url: https://arxiv.org/abs/2612.16826
date: 2026-12-15
---

# EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents

Benchmarks for tool-using agents should measure task performance, not fact recall, lenient grading, or luck with a working search engine. We introduce EvidenceQuest, a benchmark of 120 Brazilian Portuguese web-agent tasks built around four requirements: capability isolation, evaluation verifiability, grader reliability, and environmental reproducibility. Tasks are woven from chains of evidence in long-lived public sources and filtered with closed-book probes; numeric answers are scored by a typed, deterministic grader without an LLM judge (99.0% agreement with human review on 300 audited answers); and a frozen snapshot serves all tools offline, so runs replay exactly. Across 26 models, scores range from 0% to 99.2%, while thirteen models without tools solve only 2.7% of attempts. Local and live scores correlate at r=0.99, yet live search endpoints can substantially affect performance (degraded in five of ten live runs, costing one model up to 15 points), making live results less reliable and reproducible. Reasoning yields mixed results: in eleven of thirteen model pairs, its larger generation budget degrades accuracy. We release the tasks, harness, snapshot, and all traces for community use and further development.
