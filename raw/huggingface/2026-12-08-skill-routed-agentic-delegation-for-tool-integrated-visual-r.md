---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11154
url: https://huggingface.co/papers/2612.11154
arxiv_url: https://arxiv.org/abs/2612.11154
date: 2026-12-08
---

# Skill-Routed Agentic Delegation for Tool-Integrated Visual Reasoning

Existing Tool-Integrated Visual Reasoning (TIVR) systems predominantly adopt a single-agent ReAct paradigm, where reasoning history, intermediate visual observations, and tool execution traces accumulate within a shared context window. As user queries become more complicated, this increasingly cluttered context degrades planning efficiency and limits scalability on complicated visual reasoning tasks. We present SAGE, a unified agentic harness for scalable TIVR through skill-routed agentic delegation. SAGE dynamically decomposes complex tasks into localized subtasks and delegates them to transient subagents operating in isolated contexts. Beyond routing task instructions, the orchestrator additionally dispatches reusable procedural skills that encapsulate effective tool-use strategies, enabling subagents to perform efficient visual reasoning without repeatedly reconstructing execution procedures. To support this architecture, we develop an automatic orchestration data engine for training the orchestrator and a trajectory-driven pipeline for constructing reusable visual skills. Extensive experiments across ten challenging visual reasoning benchmark settings demonstrate that SAGE achieves leading or competitive performance, while its context-isolated architecture provides better separation of global planning and local execution contexts. Our results show that skill-routed delegation provides an effective and scalable paradigm for complex tool-integrated visual reasoning.
