---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.39594
url: https://huggingface.co/papers/2612.39594
arxiv_url: https://arxiv.org/abs/2612.39594
date: 2026-12-24
---

# Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness

Disaggregated asynchronous RL (Async RL) assigns training and rollout to dedicated GPU nodes to reduce GPU idle time in LLM post-training. How stale data affects stability remains unclear. Prior work focuses on upper bounds such as maximum weight staleness (W_{max}), but staleness depends on how the train:rollout node ratio balances trainer consumption and rollout generation. We formalize how the node ratio shifts execution between train-bound and rollout-bound regimes and determines step time and staleness via a steady-state queueing relation, validating this analysis across 59 reasoning RL runs (Qwen3-4B, Qwen3-30B-A3B) and multi-turn agentic RL. Once rollout regeneration no longer limits batch supply, relaxing W_{max} yields no throughput gain in either regime and increases staleness in the train-bound regime, while overly tight W_{max} settings discard completed rollouts. In reasoning RL, balancing the node ratio over a train-bound allocation improves steady-state update throughput by 1.80--2.15times, reduces 300-step wall-clock time by 1.70--2.11times, and accelerates time to target AIME accuracy by 1.47--2.24times at comparable or higher final accuracy, with staleness near 2--3 on the rollout-bound side of the balance point. Across all 59 runs, all eight collapses occur under train-bound allocations above staleness 15. Sample-level loss maintains stability at higher staleness than token-level loss, and train--rollout log-probability mismatch normalized by each run's early-step mean anticipates all eight observed collapses before training reward declines. Multi-turn agentic RL exhibits the same bottleneck and queueing behavior, where higher in-flight concurrency raises empty-buffer staleness. We recommend balancing the node ratio first, then setting W_{max} as an upper bound on staleness.
