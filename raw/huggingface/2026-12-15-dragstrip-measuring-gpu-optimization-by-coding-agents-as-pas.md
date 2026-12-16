---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.21036
url: https://huggingface.co/papers/2612.21036
arxiv_url: https://arxiv.org/abs/2612.21036
date: 2026-12-15
---

# Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation

A high pass rate can hide large differences in the speed of generated GPU programs. We introduce Dragstrip, a benchmark that asks coding agents to port 258 OpenMP C++ programs to CUDA. Its public grader checks outputs on hidden inputs and times each submission against a direct CUDA port on an NVIDIA H100. Timing covers the entire program, including host computation and data transfers. We evaluate fifteen model-agent configurations. Pass rate is the fraction of tasks an agent solves, and speedup coverage is the fraction on which it also exceeds a target speedup. Every task has a passing submission, but only 169 have one with a speedup above 10times. The four configurations with the highest pass rates solve 95-97% of tasks, yet their tenfold coverage ranges from 29% to 59%. Astra 6.2 passes one fewer task than Sol 6.1 but exceeds 10times on 153 tasks, compared with 74 for Sol. Astra also achieves a higher speedup on 232 of the 246 tasks both solve. Even at nearly identical pass rates, the choice of agent can more than double the number of programs that meet a performance target.
