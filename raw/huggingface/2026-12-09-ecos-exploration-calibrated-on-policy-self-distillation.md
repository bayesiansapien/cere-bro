---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.09310
url: https://huggingface.co/papers/2612.09310
arxiv_url: https://arxiv.org/abs/2612.09310
date: 2026-12-09
---

# ECOS: Exploration-Calibrated On-Policy Self-Distillation

On-policy self-distillation (OPSD) provides dense token-level supervision on a student's own trajectories. Reward extrapolation strengthens this supervision by amplifying teacher--student log-probability gaps, producing more discriminative targets that can improve student learning. However, we observe that training with extrapolated targets can be highly unstable across random seeds, with some runs collapsing within only a few training steps. Further analysis reveals a consistent signature of these failures: the entropy of the student's generation drops abruptly, sampling becomes nearly deterministic, and the model produces short, degenerate outputs. To mitigate this instability, we introduce Exploration-Calibrated On-policy Self-distillation (ECOS). ECOS estimates each extrapolated target's effect on generation entropy, preserves targets whose entropy reduction remains consistent with the teacher, and recalibrates those that would reduce entropy too aggressively. Experiments across fifteen task--scale settings show that ECOS achieves superior task performance with improved cross-seed stability.
