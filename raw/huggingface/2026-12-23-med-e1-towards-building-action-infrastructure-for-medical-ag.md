---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.35112
url: https://huggingface.co/papers/2612.35112
arxiv_url: https://arxiv.org/abs/2612.35112
date: 2026-12-23
---

# med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement

Tackling a clinical task often requires a medical agent to consult reference sources and to judge whether their recommendations apply to the patient at hand. The sources, the tools that reach them and the clinical skills that guide their use form the agent's action infrastructure. However, building and maintaining such infrastructure by hand becomes impractical as an agent covers more specialties and tasks. To address this, we present med-e1, a plugin library that pairs stepwise clinical skills with 15 tools for consulting 75 reference sources, and the evolution engine that built it through plugin-level recursive self-improvement. Specifically, a step proposer reads a task agent's sessions and edits the plugins, using sources that human supply on request, and validation tasks periodically decide whether the edited library is kept or rolled back. An outer proposer further revises the strategy that guides later step proposers, which lets the evolution mechanism evolve itself. The engine also guards against fitting plugins to individual tasks and isolates roles and services. Evolved with Qwen3.8-27B, med-e1 consistently improves the agent on MedXpertQA, HealthBench Professional, and MentalHealthBench over the same agent without plugins. The evolved plugins also transfer to base models from several other model families. These results show that integrating generalizable medical plugins is an effective way to improve the performance of medical agents. We release the engine and the plugin library, and hope to build an open ecosystem of action infrastructure for medical agents together with the community.
