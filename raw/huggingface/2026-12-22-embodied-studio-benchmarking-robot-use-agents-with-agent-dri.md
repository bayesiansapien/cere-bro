---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.33569
url: https://huggingface.co/papers/2612.33569
arxiv_url: https://arxiv.org/abs/2612.33569
date: 2026-12-22
---

# Embodied Studio: Benchmarking Robot-Use Agents with Agent-Driven Task Generation

Frontier multimodal large language models (MLLMs) are increasingly used as robot-use agents (RUAs), and their rapid progress quickly saturates fixed evaluation suites. Keeping evaluation ahead of these policies requires a steady supply of new tasks, but existing simulation benchmarks are confined to what their asset and component libraries support. We present Embodied Studio, an agent-driven platform that turns task descriptions, written as text, images, and scoring rules, into executable simulated tasks. For each task, the agent implements the required scene, physics, and scoring code, refines it with feedback from independent critics, and can later edit it into harder variants. Using Embodied Studio, we construct RoboCha-40, a benchmark of 40 tasks at three difficulty levels that tests reasoning and precision as well as dynamic manipulation and heterogeneous multi-robot cooperation, two capabilities seldom found in prior benchmarks. We evaluate 10 configurations from five MLLM families on a public leaderboard, where the strongest succeeds in only 55.0% of episodes overall and 30.0% on cooperation tasks. Together, Embodied Studio and RoboCha-40 provide a benchmark that can grow alongside the policies it evaluates.
