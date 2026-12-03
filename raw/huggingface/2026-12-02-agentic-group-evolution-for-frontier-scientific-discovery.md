---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00750
url: https://huggingface.co/papers/2612.00750
arxiv_url: https://arxiv.org/abs/2612.00750
date: 2026-12-02
---

# Agentic Group Evolution For Frontier Scientific Discovery

We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind agent reviewers, who test what it claims against what it shows; an objection backed by checkable evidence blocks it, and accepted results enter a library that every agent builds on. With ten agents on a model available through a public API, Group Evolution ranks first on TCSExam-Lite, a benchmark of theoretical computer science research, and finds a transaction scheduling program whose makespan is below the best published result. Beyond benchmarks, Group Evolution designed an algorithm for adversarial bandits with polylogarithmic memory with an optimal (up to a polylogarithmic factor) expected regret of mathcal{O}(nT) and passed the Lean kernel check. This directly resolves a frontier learning theory open problem listed by from SODA 2026, demonstrating the potential of advancing the frontier of real-world scientific discovery. Compared with baselines, our system resolves this open problem in one 15.6-hour run, while no baseline, including frontier agents like GPT-6 Astra with Codex, reaches this bound within 24 hours. The code of this paper is available at https://github.com/xingsixue123/Group-Evolution
