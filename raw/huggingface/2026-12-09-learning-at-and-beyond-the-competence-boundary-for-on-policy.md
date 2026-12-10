---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.06757
url: https://huggingface.co/papers/2612.06757
arxiv_url: https://arxiv.org/abs/2612.06757
date: 2026-12-09
---

# Learning at and Beyond the Competence Boundary for On-Policy Post-Training

On-policy post-training adapts learning to a model's current behavior, while adaptive curriculum learning adjusts task selection to its evolving competence. Yet adapting responses and selecting from existing tasks still leaves a critical gap: persistent failures reveal capability deficits but do not by themselves create the new practice needed to overcome them. To address this gap, we propose CASE, a Competence-Aware Selection with Error-targeted generation framework for adaptive on-policy post-training. CASE adapts both the response and task distributions: at each round, it retains tasks near the student's current competence boundary and uses a teacher agent to diagnose recurring failures and generate verified intermediate problems targeting the underlying weaknesses. The student then learns from freshly sampled responses on the selected and generated tasks using group relative policy optimization with executable rewards. We evaluate CASE with Qwen-3.5-9B across code, math, and finance, including analyses of task selection, error-targeted generation, and teacher choice. The results show complementary gains from selection and generation, with an average pass@1 improvement of 7.69 percentage points over the base model on out-of-domain benchmarks.
