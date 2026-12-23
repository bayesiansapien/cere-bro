---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.35146
url: https://huggingface.co/papers/2612.35146
arxiv_url: https://arxiv.org/abs/2612.35146
date: 2026-12-22
---

# Datum: A Simple yet Surprisingly Strong Baseline for Native Robot-Use Agents

We study how to post-train open-weight vision-language models as native robot-use agents (RUAs) that generate text commands directly from images, robot state, and instructions. PEAR trained a 27B vision-language model using online reinforcement learning (RL) in simulation and demonstrated zero-shot transfer to real robots. However, when we applied the same approach to Qwen3.5-4B on LIBERO, the model succeeded in only 4 of 1,952 attempts, too few for a single policy update. To address this cold-start problem, we introduce Datum, a simple approach to supervised fine-tuning (SFT) that requires neither human demonstrations nor a stronger teacher model. Datum uses simulator state to generate scripted demonstrations that provide supervision for both reasoning and actions. We augment these demonstrations to help the agent generalize across action representations and recover from execution errors. Surprisingly, SFT alone enabled Datum-4B to match PEAR-27B on LIBERO (74.3% vs. 74.4% success) using about 1/880 of PEAR's estimated training compute on this benchmark. Datum-4B also transferred zero-shot to a real robot while largely retaining its general capabilities. Further online RL raised LIBERO success to 80.6%, with the largest gains on multi-stage tasks that combined familiar skills. Our findings suggest that online RL can improve the reliability of skills learned from demonstrations, while acquiring new skills from task rewards alone remains challenging.
