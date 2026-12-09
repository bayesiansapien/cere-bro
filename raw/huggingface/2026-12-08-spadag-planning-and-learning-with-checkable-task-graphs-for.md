---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.09018
url: https://huggingface.co/papers/2612.09018
arxiv_url: https://arxiv.org/abs/2612.09018
date: 2026-12-08
---

# SpaDAG: Planning and Learning with Checkable Task Graphs for Spatial Reasoning

As vision-language models (VLMs) become increasingly capable of using tools, VLM-based agents can solve spatial reasoning problems by invoking 3D reconstruction systems, perception models, and other tools. Most existing agents, however, interleave planning and execution within one long chain of tool calls, leaving intermediate results undeclared and unchecked and allowing early errors to propagate to the answer. We introduce SpaDAG, a structured planner-executor agent for spatial reasoning that first translates each question into a checkable task graph and then executes it node by node. In the task graph, nodes declare their inputs and output contracts, while edges encode the data flow between nodes. A free-form code agent then adapts its tool use to execute each node. At node boundaries, tool usage and outputs are checked, triggering revisions when needed. The structured plan makes each node's output traceable and checkable, allowing problems that might remain hidden within a long trajectory to be exposed at the node level. Moreover, as a translator from questions to executable DAGs, the planner can be improved independently by learning from execution-verified plans, without requiring complex reward optimization over execution trajectories. Across five spatial reasoning benchmarks, SpaDAG achieves an average score of 72.3, compared with 65.2 for the strongest baseline, SpatialClaw, using the same backbone and tools.
