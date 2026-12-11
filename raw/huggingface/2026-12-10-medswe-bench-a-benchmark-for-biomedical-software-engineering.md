---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.01540
url: https://huggingface.co/papers/2612.01540
arxiv_url: https://arxiv.org/abs/2612.01540
date: 2026-12-10
---

# MedSWE-Bench: A Benchmark for Biomedical Software Engineering Agents

Biomedical software can pass its tests and still produce a scientifically invalid result. Existing benchmarks offer limited coverage of this failure mode. Coding tasks drawn from public pull requests may expose solutions during pretraining, while biomedical agent benchmarks rarely test repository-level changes across languages against independent checks of scientific correctness. We introduce MedSWE-Bench, a benchmark of 81 feature-level tasks drawn from 33 open-source repositories across eight biomedical domains and eight programming languages. We construct the tasks with MedCarve, a multi-agent framework that derives tasks from repository source code, omits governing formulas from prompts, and tests whether hidden checks catch plausible scientific errors. Agents work in offline containers with repository history removed. Of the six reasoning models evaluated, GPT-6.2 Sol and Claude Fable 5 achieved the highest solve rates at 49.4% and 45.7%, respectively. All six models failed on 27 of the 81 tasks (33.3%). The two proprietary models averaged 3.1 times the solve rate of the four open-source models, which used 27 times as many prompt tokens per verified solution. Agents attempted to recover reference code in 75.1% of runs. An audit of 359 genuine failures found that 86.1% arose when agents misidentified a scientific requirement or implemented it incorrectly. More than 80% of patches in each of these two categories passed the agents' own tests, showing how a local test can reproduce the same scientific mistake as the code it checks.
