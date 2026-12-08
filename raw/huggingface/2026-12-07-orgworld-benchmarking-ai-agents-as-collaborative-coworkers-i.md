---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.038571+00:00
arxiv_id: 2612.04464
url: https://huggingface.co/papers/2612.04464
arxiv_url: https://arxiv.org/abs/2612.04464
date: 2026-12-07
---

# ORGWorld: Benchmarking AI Agents as Collaborative Coworkers in Realistic Company Environments

Can an agent carry out a full day of organizational work correctly without supervision? Such work requires an agent to infer obligations, reprioritize ongoing work as conditions change, and coordinate with colleagues under time constraints. Existing agent benchmarks provide limited evidence of whether agents can reliably fulfill organizational responsibilities under these combined demands. We introduce ORGWorld, a benchmark of 56 simulated company environments, each a full nine-hour workday built around nine business systems, a company handbook, and 15 simulated colleagues. Each workday combines routine operational responsibilities with a cross-department project whose subtasks only colleagues can complete, requiring agents to carry company procedures through dependent steps and maintain progress across responsibilities as new events arrive. We combine expert review and solvability checks with programmatic verification of business outcomes, prohibited actions, and temporal constraints. A workday is solved only when all required responsibilities are completed and no prohibited action occurs. Across 18 frontier models, Claude Fable 5.2 solves 69.6% of workdays and Gemini 4 Carbon solves 55.4%, while 13 models remain below 20%. These results reveal a substantial gap between current frontier agents and the reliability required to carry out organizational work autonomously.
