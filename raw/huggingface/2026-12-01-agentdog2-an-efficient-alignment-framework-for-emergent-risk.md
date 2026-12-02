---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.645583+00:00
arxiv_id: 2611.41434
url: https://huggingface.co/papers/2611.41434
arxiv_url: https://arxiv.org/abs/2611.41434
date: 2026-12-01
---

# AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks

Recent large language model (LLM) agents exhibit promising capabilities on complex long-horizon tasks yet introduce more challenging and covert safety risks. In this work, we propose an efficient framework for characterizing, evaluating, and mitigating these risks in long-horizon agent tasks. Specifically, we update the agentic safety taxonomy to accommodate emergent risks from long-horizon execution scenarios with ATBench-Pro. We further develop ManipulationArena and introduce goal manipulation attack methods, which frequently occur in long-horizon agent tasks. To identify these risks more efficiently, we train AgentDoG2, AgentDoG-Jev, and AgentDoG-Step (0.8B, 2B, 4B, 8B, and 9B parameters) for trajectory- and step-level safety evaluation, outperforming closed-source models (e.g., GPT-6.1-Sol) with almost 100x speedup compared to AgentDoG1.5. Finally, we explore a preliminary safe agentic recursive self-improvement method with AgentDoG for auto-alignment. Extensive experimental results indicate that the AgentDoG2 family and the proposed attack method achieve state-of-the-art performance in diverse and complex long-horizon agentic scenarios. All models and datasets are openly released.
