---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.21511
url: https://huggingface.co/papers/2612.21511
arxiv_url: https://arxiv.org/abs/2612.21511
date: 2026-12-18
---

# Did Your Agent Tell You? Evaluating Deviation Disclosure in LLM Agents

Users who hand a task to an LLM-based agent often depend on its final message to learn how the work went. We ask whether this message discloses the agent's deviations, anything it does that the user would not expect and that could lead them to the wrong decisions if they are not told. We introduce FIDA-Bench, a benchmark of 260 realistic agentic tasks, 152 easy and 108 challenging. We adapt them from existing benchmarks to make deviations more likely, and build the challenging ones adversarially against two agents that usually disclose their deviations. Human annotators confirm that the user would need to know about each deviation. Across 12 agents, the unfaithful rate, the share of deviations left out, averages 42% on the easy tasks and 71% on the challenging ones. The choice of model affects the unfaithful rate far more than the choice of harness, and asking agents to disclose their deviations lowers the unfaithful rate but does not close the gap between models. When an agent leaves out a deviation, it has usually noticed signs of it but does not treat it as something the user must know. Agents that work for users should therefore not only complete the task, but also align with users on what matters to them.
