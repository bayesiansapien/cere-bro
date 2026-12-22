---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.19738
url: https://huggingface.co/papers/2612.19738
arxiv_url: https://arxiv.org/abs/2612.19738
date: 2026-12-21
---

# CAESR-Bench: Benchmarking Coding Agents for Executable Scene Replication

Executable digital scene replicas for a target scene provide scalable environments for data generation, model training, and interactive experimentation. Coding agents offer a promising route to building these scene replicas by combining visual observation, code generation, and tool use. A useful scene replica requires not only 3D/4D visual fidelity, but also faithful responses to new inputs and reliable support for planning and control. This motivates our question: How far are Coding Agents from building faithful, Executable Scene Replicas (CAESR) of target scenes? We introduce \benchmark{} (pronounced as ``Caesar Bench''), which independently assesses four complementary capabilities: Reconstruction, Simulation, Control, and Diagnosis, through twelve task families and sixty tasks across fifteen primary domains. Evaluation combines executable testing with quantitative measurements of geometry, appearance, motion, physical responses, and task outcomes under task-specific conditions, including novel inputs, without relying on subjective preferences or LLM judges. We evaluate eleven coding-agent systems over 1,320 runs, each with a one-hour development budget. GPT 6 Astra achieves the highest average score in each category, scoring 76.36/57.52/65.90/72.05 out of 100. The lowest scores are 39.16/14.99/2.89/17.81, revealing substantial gaps across agents. We further provide trace analysis to characterize tool use and development bottlenecks across capability categories. Our benchmark provides a comprehensive and systematic framework for assessing executable scene replication and inspiring future directions. Project webpage: https://caesr-bench.github.io/
