---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.31345
url: https://huggingface.co/papers/2612.31345
arxiv_url: https://arxiv.org/abs/2612.31345
date: 2026-12-23
---

# AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning

While proprietary vision-language models (VLMs) have demonstrated remarkable performance in robot manipulation, the recipe for training a corresponding open-source robot-use agent remains an open question. To this end, we present AuroRUA, a robot-use agent trained with a proper harness and an effective self-training scheme. We design a harness comprising a complementary toolset, offering alternative perception and execution solutions in challenging tasks while remaining simple to learn. We further propose reflective fine-tuning (ReF^2T), a reflection-guided self-training method that improves the agent by learning from its own mistake-recovery trajectories. Unlike unguided self-exploration from the beginning of a task, ReF^2T guides the agent on both where to explore, by resuming exploration from the turn at the root of the failure, and how to explore, by leveraging reflections from an audit agent to discover more promising solutions. This enables more effective and targeted learning from failures. Trained with LIBERO assets in pure simulation with a single Franka arm, AuroRUA generalizes effectively to real-world unseen objects and tasks, using previously unseen AgileX Piper single-arm and bimanual setups. Quantitatively, AuroRUA achieves an 80.9% success rate on all four suites of LIBERO-PRO, with better generalization on ManiSkill3 than prior methods. Additionally, AuroRUA executes 5-50times faster than prior methods with extensive reasoning.
