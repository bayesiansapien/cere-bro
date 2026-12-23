---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.32326
url: https://huggingface.co/papers/2612.32326
arxiv_url: https://arxiv.org/abs/2612.32326
date: 2026-12-22
---

# MiaodaBench: Benchmarking End-to-End Application Construction

Coding agents increasingly build complete applications from natural-language prompts, yet existing benchmarks evaluate function synthesis, repository issue fixing, or single-page web generation under holistic preference, leaving end-to-end delivery of runnable, well-designed applications unmeasured. We present MiaodaBench, distilled under strict desensitization and deduplication from production traffic of Miaoda, a commercial no-code application-generation platform, across five categories: web apps, tools, games, mini programs, and mobile apps. MiaodaBench provides (i) 184 tasks from anonymized user requests, each pairing the raw query with a structured Product Requirements Document (PRD), an operational rubric, and a difficulty tier (D1-D4); (ii) a containerized construction harness reimplementing Code Arena with sealed, restorable artifacts; and (iii) an interactive dual-axis reward agent scoring usability via live browser operation and aesthetics via a versioned nine-dimension (47-item) rubric distilled from production design reviews. MiaodaBench jointly evaluates functional usability and visual aesthetics under reproducible criteria without collapsing them into a single composite score. Across nine frontier models, four metrics crown three different leaders: Qwen3.8-Max on excellent rate (60.9%), Kimi K3 on usable rate (91.3%), and Qwen3.8-Flash on aesthetic mean and pass rate (84.90, 39.7%). Task difficulty rather than category decides rankings: both axes drop sharply at the D3 -> D4 cliff, where cross-model usability spread widens from 8.5 to 45.5 points, while 55.6% of aesthetic discrimination stems from one positive dimension measuring deliberate visual highlights over defect avoidance. We release the task suite, harness, reward agent, and evaluation artifacts.
