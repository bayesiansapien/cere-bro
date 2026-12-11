---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.13699
url: https://huggingface.co/papers/2612.13699
arxiv_url: https://arxiv.org/abs/2612.13699
date: 2026-12-10
---

# TWMI-Bench: Benchmarking Active Visual Agents across Multiple Images

Multimodal large language models are evolving from passive visual perceivers into active visual agents that transform images with tools or code, a paradigm known as Think-with-Images (TWI). However, existing evaluations largely center on a single focal image, use small fixed tool inventories, and provide rigid process supervision, leaving coordinated visual operations across images largely untested. We introduce TWMI-Bench, a benchmark for Think-with-Multiple-Images (TWMI). It contains 1,349 human-verified tasks across eight capability categories, stratified by three difficulty levels and strong versus weak inter-image dependencies. We evaluate ten representative MLLMs under four protocols: Direct, Tool, Tool Search, and Code. The tool-based protocols expose 61 single- and multi-image visual tools. Beyond final-answer accuracy, our flexible process-level evaluation measures trajectory intent, step correctness, and tool-use efficiency while accommodating equivalent operations and valid execution orders. Results reveal a substantial capability gap: the strongest model reaches only 62.86% accuracy, while specialized TWI models remain below 29%. Tool access is not uniformly beneficial, improving GPT-5.4 Thinking by 11.16 percentage points but reducing Thyme by 4.92 points. Moreover, most models severely underuse multi-image tools relative to expert trajectories, and higher-quality trajectories consistently align with better final-answer accuracy. Together, these findings show that effective TWMI depends not on tool access alone, but on an agent's ability to select and coordinate appropriate visual operations across images. Code is available at https://github.com/lxysl/TWMI-Bench.
