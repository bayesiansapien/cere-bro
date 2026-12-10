---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.10395
url: https://huggingface.co/papers/2612.10395
arxiv_url: https://arxiv.org/abs/2612.10395
date: 2026-12-09
---

# AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents

AutoResearch Arena benchmarks end-to-end computational research using shared task specifications and adapters that preserve each agent framework's native workflow. Unlike evaluations that rely heavily on fixed baselines, our suite includes four from-scratch tasks and one with PPO starter code, preserving each framework's native workflow. The benchmark reports final-artifact scores, trajectories from logged measurements, and six-dimensional process assessments grounded in plans, experiment traces, reports, and execution logs. Across seven frameworks and four model configurations, 125 of 140 evaluation conditions yielded valid task scores. Where scores were comparable, the leading framework varied by task and model. An audit of one run uncovered an unsupported sensitivity claim and a change to the final estimator with no recorded retest. Separate measurement audits found that trajectory metrics were sensitive to logging choices and that agreement between two judges varied by process dimension. Code and benchmark results are available in the GitHub repository and on the live leaderboard.
