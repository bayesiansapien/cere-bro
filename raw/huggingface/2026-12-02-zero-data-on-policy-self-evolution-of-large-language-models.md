---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00577
url: https://huggingface.co/papers/2612.00577
arxiv_url: https://arxiv.org/abs/2612.00577
date: 2026-12-02
---

# Zero-Data On-Policy Self-Evolution of Large Language Models

On-policy self-distillation (OPSD) pairs training problems with privileged information to supervise a model's own rollouts. The learning value of each pair depends on the current model, making effective pairs difficult to curate. We introduce On-Policy Self-Evolution (OPSE), a zero-data method in which the model acts as a synthesizer, writing problems around strategies it might overlook as a solver. It expresses each strategy in a hint that only the teacher sees. The synthesizer's GRPO reward scales with hint-induced teacher-student divergence only when the hint preserves the model's majority answer (the most frequent sampled answer) and increases its share of completed responses. Each training round distills the student on generated problem-hint pairs with the lowest divergence early in student responses. The updated student initializes the next round. Across three model families and four competition math benchmarks, one round improves average accuracy by 1.5-3.3 points, versus at most 0.7 for zero-data baselines and 0.3 for OPSD and GRPO on curated data. Qwen3-4B rises from 55.7% before training to 59.0% after one round and 62.6% after three. Code is available at https://github.com/GasolSun36/OPSE.
