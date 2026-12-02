---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.653990+00:00
arxiv_id: 2611.38731
url: https://huggingface.co/papers/2611.38731
arxiv_url: https://arxiv.org/abs/2611.38731
date: 2026-12-01
---

# Metacognitive Unison Self-Evolution

While artificial agents can resolve complex, real-world tasks, they remain largely fixed after deployment, limiting their applicability in dynamic, open-ended environments. Achieving the continuous adaptability required by lifelong systems calls for a paradigm shift toward agent evolution. Although often viewed as recent, adapting artificial agents spans decades, tracing back to early chatbots relying on human-engineered maintenance. Existing evolution methods differ in their autonomy in managing adaptation and obtaining supervision, and in the scope of component optimization, motivating a unified framework. We formalize agent evolution through an evolutionary strategy that characterizes how continuous adaptation is organized. Building on this formalization, we organize agent evolution into a five-stage spectrum, from human-engineered maintenance to recursive meta-evolution, along three dimensions: evolutionary autonomy, supervision autonomy, and optimization scope and coordination. Grounded in this framework, we propose Metacognitive Unison Self-Evolution (MUSE), a prototype targeting Stage-4 metacognitive self-evolution. MUSE comprises three mechanisms: (i) metacognitive gating that determines when to evolve, diagnoses capability gaps, and routes optimization demands, (ii) interaction-grounded self-supervision that constructs supplementary tasks and rewards from interaction evidence to complement available oracle supervision, and (iii) coordinated component evolution that combines inner-component refinement with inter-component synchronization across the parametric core and symbolic assets. Experiments on APPWorld support the practical feasibility of these mechanisms, and component comparisons, supervision audits, and multi-round analyses characterize their contributions to capability improvement and evolutionary efficiency. Project page: https://agentevolution-muse.github.io/
