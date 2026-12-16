---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20551
url: https://huggingface.co/papers/2612.20551
arxiv_url: https://arxiv.org/abs/2612.20551
date: 2026-12-15
---

# SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis

Sustained LLM self-evolution depends on continually generating training data suited to the model's current state rather than relying on static corpora or manually escalating surface complexity. We introduce SENS (Self-Evolution via Needs-Driven Synthesis), which uses a model's post-RL copy to expose capability gaps via token-level KL divergence, synthesizes targeted problems within a fixed pipeline, and iterates self-evolution via on-policy distillation (OPD) and reinforcement learning (RL). Starting from a base model forked into student and teacher copies, SENS performs one cold-start RL update on 1,024 external math problems and then operates entirely without external problem banks under a fixed finite-integer interpreter. Each round trains a synthesizer to amplify teacher-student conditional divergence, transfers preferences via OPD, re-selects RL problems by combining divergence with verifiable accuracy advantage, and runs GRPO from a student copy to form the next teacher. Over nine self-generated rounds on Qwen3-4B, SENS raises the six-benchmark math average by 24.28 percentage points above the cold-start teacher to 68.05% (AIME2024: 28.96% to 60.42%), transferring across mathematical structures to geometry and continuous math (45.33% of AIME net gain) and zero-shot to coding. Mechanistic analysis explains why this loop works: same-architecture teachers allow small-budget synthetic OPD to reliably absorb policy preferences, outcome-advantage re-selection isolates residual gaps even when average token distributions are close, and each RL round introduces new update directions rather than repeating prior extrapolation.
