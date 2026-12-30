---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.42483
url: https://huggingface.co/papers/2612.42483
arxiv_url: https://arxiv.org/abs/2612.42483
date: 2026-12-29
---

# Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance

Large language model (LLM) agents fall short in group workflows because single-user designs overlook distributed knowledge, diverging goals, and asymmetric decision authority. Team agents use one or more software agents to help interdependent human members coordinate information, shared state, and joint action. Yet adding agents does not guarantee better teamwork: without cross-stage governance, they can lose attribution and approval status, leak private context across channels, and shift checking and repair onto humans. Prior surveys examine group interaction, agent communication, multi-principal authority, and privacy separately, rarely tracing cross-stage transitions or evaluation boundaries. This survey makes three contributions. First, we formalize the multi-user setting, team agent, and team-agent task. We distinguish the number of human users from the number of software agents and organize the literature around six themes. Second, we compare mechanisms for information sharing, team memory, requirement processing and task planning, collaborative execution, privacy and permission governance, and result verification and feedback reuse. We distinguish evidence from real teams, single-human studies, simulated multi-user settings, and pure-agent benchmarks, and catalog selected code and data resources. Third, we examine how locally successful mechanisms can fail across stages and outline open problems in decision-state tracking, permission continuity, commitment stability under replanning, and joint human--machine cost evaluation. This synthesis provides a basis for designing, governing, and evaluating team agents. All the related resources, including research papers, open-source data, and projects, are collected for the community in https://github.com/hw082/awesome-team-agents.
