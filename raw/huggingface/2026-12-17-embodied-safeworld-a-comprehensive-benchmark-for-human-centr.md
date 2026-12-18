---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.158288+05:30
arxiv_id: 2612.21936
url: https://huggingface.co/papers/2612.21936
arxiv_url: https://arxiv.org/abs/2612.21936
date: 2026-12-17
---

# Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI

As Embodied AI advances in perception, prediction, and control, safety evaluation becomes increasingly critical before real-world deployment. Yet existing safety evaluations primarily emphasize machine-centric safety, which focuses on robotic motion and physical constraints while overlooking that physical compliance does not guarantee real-world harmlessness and that safety depends on both the task and the environment. To address these limitations, we advocate an extension toward human-centric safety, which focuses on whether robotic behaviors cause real-world harm to humans and other stakeholders. Building on this, we propose Embodied-SafeWorld, a comprehensive benchmark for human-centric safety in embodied AI. Embodied-SafeWorld first introduces a hazardous world generation pipeline that derives hazard mechanisms from broad safety concepts and leverages them to synthesize diverse hazardous scenarios. Based on this, we construct ESW-Vista for behavior generation and ESW-Arena for simulated execution, comprising 21.6K pairs of hazardous and safe tasks across 9 risk categories and 6 task dimensions. A dynamic self-evolving red teaming module further explores model-specific vulnerabilities through feedback from the target model and accumulated experience. Evaluations of 23 models across 4 model families reveal widespread human-centric safety deficiencies.
