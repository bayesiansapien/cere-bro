---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.36561
url: https://huggingface.co/papers/2612.36561
arxiv_url: https://arxiv.org/abs/2612.36561
date: 2026-12-23
---

# MedTrace: Step-Verifiable Data and Reinforcement Learning for Medical Image Reasoning

Reinforcement learning with verifiable rewards (RLVR) has advanced medical vision-language models (Med-VLMs), yet outcome-only supervision leaves intermediate visual reasoning unverified. Reliable diagnosis demands a rigorous clinical trajectory before reaching a conclusion; collapsing this multi-step process into a single scalar reward allows correct answers to mask severe visual hallucinations while leaving errors untraceable. In this work, we introduce MedTrace, a family of Med-VLMs built upon Qwen3.5 and trained via step-grounded reinforcement learning. Specifically, we decompose each response into reading steps, from the examination and the findings in each image to the conclusion, verify each step against existing image annotations, and credit the resulting reward only to the step that earned it, turning ordinary annotations into process supervision without reference reasoning traces. Existing annotations, however, are scattered across heterogeneous formats and rarely cover multi-image questions. We therefore construct MedTrace-Data, which unifies them into step-level references and composes multi-image, multi-slice, and knowledge-intensive queries whose references are known by construction. Scaled to 4B and 9B and extended via MedTrace-Next (reasoning-oriented curation and second-stage RL), our models excel across single- and multi-image regimes: MedTrace-9B reaches 62.6\% on MedFrameQA, while MedTrace-9B-Next achieves the highest average across six benchmarks. Under the same Stage~1 data and training budget, MedTrace leads five answer-level and two step-level RL baselines by 1.00 to 3.14 percentage points on the six-benchmark average.
