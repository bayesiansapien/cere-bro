---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.162264+05:30
arxiv_id: 2612.25663
url: https://huggingface.co/papers/2612.25663
arxiv_url: https://arxiv.org/abs/2612.25663
date: 2026-12-17
---

# NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses

Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose NavRSI, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce NavSkill, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.
