---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10424
url: https://huggingface.co/papers/2612.10424
arxiv_url: https://arxiv.org/abs/2612.10424
date: 2026-12-08
---

# ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration

Long-form video understanding requires localizing and integrating sparse evidence within a constrained context budget, where passive perception offers limited flexibility for acquiring query-relevant observations. Although video agents inspired by "thinking with images" introduce interactive visual tools, many still rely on coarse initial frame scans to localize candidate regions, which has challenged the resolution of the fundamental trade-off between temporal coverage and sampling density. To this end, we introduce ParaOmniAgent, a native omnimodal agent that synergizes active media exploration with parallel sub-agent delegation. ParaOmniAgent actively interrogates audio-visual streams, dynamically modulating sampling density and spatial resolution according to reasoning demands while retaining directly acquired raw media for cross-round reasoning. To alleviate the context memory bottleneck, we design a SubAgent tool that executes delegated subtasks in parallel within isolated contexts, guided by task-specific prompts from the main agent, and returns concise textual findings. To operationalize this framework, we couple mixed agentic supervised fine-tuning with Joint Main--Sub Group Sequence Policy Optimization (JMS-GSPO). By propagating trajectory-level advantages from the main agent, JMS-GSPO jointly optimizes main agent orchestration and sub-agent perception without requiring auxiliary subtask rewards. Extensive experiments demonstrate that ParaOmniAgent achieves state-of-the-art performance, consistently outperforming the agentic and static models. Compared with the end-to-end baseline, ParaOmniAgent delivers average absolute gains of 8.3, 16.2, 5.8, and 12.4 percentage points on the VQA, TG, AVQA, and L-AVQA tasks, respectively, while using fewer total tokens.
