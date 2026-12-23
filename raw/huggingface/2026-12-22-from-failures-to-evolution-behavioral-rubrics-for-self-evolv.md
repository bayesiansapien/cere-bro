---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.33053
url: https://huggingface.co/papers/2612.33053
arxiv_url: https://arxiv.org/abs/2612.33053
date: 2026-12-22
---

# From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses

Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and structured feedback to iteratively modify agent systems, they typically lack an intermediate behavioral specification that separates what the agent should do from how the harness realizes it. Such a specification should capture desired behaviors, applicable contexts, and boundary constraints while remaining independent of specific harness implementations. We propose rubric-guided harness evolution (RHE), which introduces behavioral rubrics as an implementation-agnostic interface between execution evidence and harness modifications. By decoupling behavioral objectives from concrete harness realizations across prompts, memory, tools, and middleware, a single rubric can guide diverse implementations of the same behavioral requirement. A hierarchical experience memory further preserves the provenance among execution evidence, behavioral rubrics, and historical realizations, enabling continual reuse across evolution iterations. We evaluate RHE on SWE-bench Verified and AppWorld across three backbone models, where it consistently outperforms existing harness-evolution and experience-based self-improvement methods. Cross-environment transfer experiments further show that behavioral rubrics discovered on SWE-bench Verified transfer effectively to AppWorld, demonstrating that behavioral rubrics enable generalizable harness evolution for self-evolving agents beyond trajectory-specific optimization.
