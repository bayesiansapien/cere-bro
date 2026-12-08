---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.044457+00:00
arxiv_id: 2612.06252
url: https://huggingface.co/papers/2612.06252
arxiv_url: https://arxiv.org/abs/2612.06252
date: 2026-12-07
---

# Agentic Data Curation: Coding Agents Can Train Policies to Privileged-Code Success Rates

Many imitation learning robot policies are trained in simulation on demonstrations from a teacher, privileged code that reads ground-truth object states and contacts. However, these policies can perform poorly and substantially underperform the privileged code that generated their data. We call the gap between the success of privileged code and that of the policies trained on its data the teacher-student performance gap. To address this gap, we introduce Agentic Data Curation, a novel, fully autonomous Agentic Robotics paradigm that uses coding agents to iteratively write code that generates demonstrations, trains policies, evaluates and analyzes their failures and refines the code to maximize policy success. We find that agents can autonomously discover and fix subtle data flaws such as long pauses, ambiguous strategies and error-prone motions. Across 25 tasks on nine benchmarks, with policies from state-based BC-RNN to the vision-language-action models SmolVLA and π_{0.5}, average robot policy success on the eleven single tasks rises from 34.5% with the benchmarks' published data and training recipes to 98.0% with Agentic Data Curation, and some policies trained in simulation can transfer to real robots zero-shot.
