---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.25624
url: https://huggingface.co/papers/2612.25624
arxiv_url: https://arxiv.org/abs/2612.25624
date: 2026-12-22
---

# Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion

Coding agents increasingly build repositories whose code becomes the starting point for future work, yet benchmarks usually score only passing immediate tests. This overlooks verbose, duplicated, or tangled spaghetti code until a later maintainer must understand or extend it. To measure downstream maintainability directly, we present SpaghettiCodeBench, a two-stage benchmark that decouples from-zero repository construction from independent maintenance. Across 30 task families, builders construct repositories over cumulative requirements, and independent maintainers then solve future maintenance tasks under a fixed 20-turn budget on each repository and a clean reference. We evaluate maintainability primarily through maintenance success (Future Pass@20) and token cost relative to the reference (Token Tax). Across 10 builder models, Future Pass@20 ranges from 50.3\% to 74.7\%, below the 93.3\% reference rate, and successful edits require 1.09times to 1.95times as many tokens as the reference. Diagnostic analysis shows that contract violations account for most failures, and higher structural burden in the built codebases correlates with higher token cost. In summary, this work provides a reproducible testbed for evaluating and developing coding agents that support sustainable software evolution beyond immediate task completion. The code and data are available at https://github.com/COOLPKU/SpaghettiCodeBench
