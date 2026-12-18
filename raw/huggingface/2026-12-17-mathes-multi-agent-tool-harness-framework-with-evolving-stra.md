---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.160591+05:30
arxiv_id: 2612.10899
url: https://huggingface.co/papers/2612.10899
arxiv_url: https://arxiv.org/abs/2612.10899
date: 2026-12-17
---

# Mathes: Multi-Agent Tool Harness Framework with Evolving Strategies for Agentic Single-view 3D Reconstruction

Coding agents have demonstrated strong 3D generation capabilities, yet accurate single-view 3D scene reconstruction remains a challenge. Their reconstruction decisions primarily rely on 2D observations, leading to frequent spatial inconsistency, missing details, and physical implausibility. Specialized 3D modules can help bridge this 2D-3D gap. However, existing methods often confine coding agents to limited stages of predefined 3D pipelines, severely limiting agents' capability. To address these limitations, we propose Mathes, a multi-agent harness framework that enables coding agents to flexibly orchestrate 3D modules and improve their use through experience. Specifically, 3D subagents autonomously orchestrate standardized 3D tool bricks into executable pipelines, review their results, and return reliable 3D evidence to the main agent, reducing tool orchestration overhead. Meanwhile, we design an evolving advisor to abstract past reconstruction issues and repair outcomes into reusable strategies, guiding agents to prioritize promising repairs. Extensive experiments on Mathes-Bench demonstrate that Mathes outperforms GPT-6 Astra across multiple metrics and generalizes across foundation models and consistently outperforms different coding harnesses.
