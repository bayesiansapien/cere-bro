---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.128663+00:00
arxiv_id: 2612.04274
url: https://huggingface.co/papers/2612.04274
arxiv_url: https://arxiv.org/abs/2612.04274
date: 2026-12-03
---

# What Survives Preregistered Testing in Multi-Agent Handoffs?

A user tells an AI assistant that a one-week delivery delay is fine, or a packaging change is fine, but not both. An orchestrator splits the request across parallel subagents. Each part passes its own check, yet the merged plan can break the rule: accepted, but wrong. We tested which handoff designs keep such requirements in seven preregistered layers with over 8,000 workflows and nine models, scored exactly with no LLM judge. We varied whether subagents see the full request or a brief, whether they return summaries or structured records, and whether the merger rereads the request. No interface effect held up across task sets. Rereading at merge helped Qwen3-8B on the original tasks (+5.6 points, Holm p = 0.028) but not on fresh tasks (+2.4, p = 0.44). Visibility and handoff-form effects varied across three task sets (I^2 = 86% and 87%). Two early effects came from the instrument: empty summaries and an orchestrator that answered instead of delegating. A replication on five new models, including two GPT-6.1 tiers, added equivalence tests. Every interface contrast (visibility, rereading, handoff form) stayed within +/-10 points for the GPT-6.1 tiers, gpt-oss-20b and Gemma-4-12B. Only GLM-4.7-Flash differed, and only where its outputs hit the length limit. A single agent reading the whole request was the cheapest design for every model, never dominated on quality and cost. With GPT-6.1 it cost under a fifth of any parallel design. Builders should start from a single context and test handoff designs on many task sets.
