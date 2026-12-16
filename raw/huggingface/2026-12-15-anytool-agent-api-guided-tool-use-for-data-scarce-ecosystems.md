---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.12533
url: https://huggingface.co/papers/2612.12533
arxiv_url: https://arxiv.org/abs/2612.12533
date: 2026-12-15
---

# AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization

Adapting tool-using agents to new API ecosystems presents two challenges. First, the scarcity of demonstrations involving unfamiliar APIs limits the initial policy's ability to generate successful trajectories. Under binary outcome rewards, GRPO assigns zero advantages when all rollouts in a group fail. Second, vanilla GRPO assigns a uniform trajectory-level advantage across generated tokens, overlooking differences among necessary, redundant, and erroneous API calls. We introduce AnyTool-Agent, a two-stage framework that leverages API specifications and sandbox execution to address these challenges. API-Guided Compositional Synthesis constructs tasks bottom-up from target API combinations and existing environment entities. Expert trajectories that pass semantic verification provide supervised fine-tuning demonstrations, while their core API sequences, after successful replay in fresh sandboxes, provide verified references for reinforcement learning. Execution-Grounded Policy Optimization (EGPO) combines reference matching, deterministic execution feedback, and within-group scarcity weighting of reference APIs to score actions without additional model inference during RL. Centered action scores multiplicatively reweight the outcome advantage while preserving the sum of action-level advantages within each trajectory. On AppWorld, our synthesis method covers 2.4 times as many distinct APIs as random exploration at 800 retained tasks per method. Compared with an AppWorld adaptation of APIGen-MT, our method yields 2.16 times as many verified demonstrations per recorded token and, under matched demonstration counts and SFT budgets, improves SFT avg@4 by 10.26 percentage points. Across three backbones on AppWorld and two on BFCL multi-turn, EGPO improves avg@4 over vanilla GRPO by 2.53-6.60 and 3.81-7.38 percentage points, respectively, from matched SFT initializations.
