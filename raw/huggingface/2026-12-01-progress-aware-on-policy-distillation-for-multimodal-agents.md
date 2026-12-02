---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.649315+00:00
arxiv_id: 2611.40952
url: https://huggingface.co/papers/2611.40952
arxiv_url: https://arxiv.org/abs/2611.40952
date: 2026-12-01
---

# Progress-Aware On-Policy Distillation for Multimodal Agents

Standard on-policy distillation (OPD) applies a uniform objective across student-visited states. In long-horizon multimodal tasks, however, local teacher alignment can become decoupled from realized student progress. We identify low-progress continuation, where compact agents continue searching or invoking tools without meaningfully updating their answer state. We present Δ-OPD, a progress-aware distillation method that conditions teacher supervision on the student's realized progress. We quantify progress through the magnitude of the step-wise change in answer readiness, which measures the student's support for the reference answer at its current state. Δ-OPD retains reverse KL for progressing interactions and applies forward KL to low-progress interactions to strengthen supervision on teacher-supported alternatives. For verified-success trajectories, it masks low-progress continuation losses when readiness exceeds the trajectory-specific successful-answer reference. The method operates entirely on student-generated trajectories, requires no additional rollouts, and introduces no inference-time overhead. Experiments on OmniGAIA, VideoDR, and VisualSimpleQA show improved average accuracy for both Qwen3.5-4B and Qwen3.5-2B students. On OmniGAIA, Δ-OPD improves Qwen3.5-4B accuracy from 40.8\% under standard OPD to 45.4\%, while reducing the budget-exhaustion rate from 15.3\% to 9.8\%, a relative reduction of 35.9\%. Ablation studies show that selecting where to apply forward KL matters beyond its overall frequency, while readiness-based masking provides further gains. Code is provided in the supplementary material.
