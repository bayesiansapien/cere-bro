---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.33998
url: https://huggingface.co/papers/2612.33998
arxiv_url: https://arxiv.org/abs/2612.33998
date: 2026-12-22
---

# Where Thought Meets the World: Anatomy of Embodied Agent Harnesses

Foundation models, including language, vision-language, visuomotor, and world-action models, have substantially expanded the capabilities of robotic systems. However, translating conditional model predictions into reliable physical operation depends on the surrounding runtime system, which we refer to as the embodied agent harness. Unlike purely digital agent harnesses in discrete, largely reversible software environments, embodied harnesses mediate interaction with the physical world under continuous dynamics, partial observability, embodiment heterogeneity, and irreversible risks. Yet the runtime mechanisms that support embodied agents remain fragmented across robotic pipelines and implementation appendices, without a unified architectural perspective. This work establishes the embodied agent harness as a first-class architectural research object and develops a closed-loop analytical framework linking deliberative reasoning with low-level control. Building on this framework, we decompose the design space around three fundamental gaps: the grounding, continuity, and experience gaps. We examine how harnesses bind model intent to action--perception contracts across sim--real backends, sustain stateful multi-timescale execution with failure recovery, and turn episodic memory into runtime adaptation and continual data flywheels. We further synthesize multidimensional evaluation metrics and examine existing benchmark coverage, identifying persistent limitations in disentangling model and harness contributions to closed-loop performance. Even as foundation models advance, moving generalist robots from resettable laboratory trials to dependable long-term deployment remains a system-level challenge that depends on model--harness co-evolution with verifiable safety and evidence-grounded adaptation.
