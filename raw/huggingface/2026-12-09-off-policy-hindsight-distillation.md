---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.08251
url: https://huggingface.co/papers/2612.08251
arxiv_url: https://arxiv.org/abs/2612.08251
date: 2026-12-09
---

# Off-Policy Hindsight Distillation

Reinforcement learning with outcome rewards, as in GRPO, assigns the same scalar reward to every token in a trajectory, which gives a sparse and increasingly weak learning signal on long, multi-turn agentic tasks. On-policy distillation (OPD) supplies a dense, per-token signal from a teacher's log-probabilities. However, it requires a teacher trained in a separate run and a second set of student rollouts, roughly doubling training cost. We propose Off-Policy Hindsight Distillation (OPHD), which obtains a dense signal within a single GRPO run. A teacher trains with GRPO as usual, while the student generates no rollouts of its own and instead replays the teacher's batches in order, with importance weighting to correct for the off-policy data. At fixed intervals, the teacher checkpoint is frozen as a look-ahead teacher that has already trained on the batches the student replays. This teacher scores every token with a bounded, normalized advantage that can train the student on its own or shape the verifiable task reward without reversing its sign. We extend the method to multiple domains (MOPHD), with one online teacher per domain. On Qwen3-8B across instruction following, search QA, and τ^2-bench, MOPHD improves mean accuracy by +3.2 points (9% relative) over GRPO and +2.0 points (5% relative) over multi-teacher OPD, at 1.15x GRPO's training time versus 1.99x for MOPD. With a single teacher, verifier-shaped OPHD improves τ^2-bench multi-turn tool use by +8.5 points (28% relative) over GRPO in mixed-domain training at 1.19x its cost, and by +5.5 points (16% relative) in single-domain training at 1.24x its cost. OPHD is a drop-in replacement for GRPO that requires no pre-trained teacher to get dense rewards.
