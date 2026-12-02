---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.645297+00:00
arxiv_id: 2611.38800
url: https://huggingface.co/papers/2611.38800
arxiv_url: https://arxiv.org/abs/2611.38800
date: 2026-12-01
---

# AAAWorld: How Far Are We From Generating AAA Games With a Single Prompt?

As Large Language Models (LLMs) advance in programming, complex game generation has emerged as a challenging testbed for spatial reasoning capability. However, evaluating generated games beyond runnability remains difficult: existing benchmarks rely mainly on programmatic checks or LLM-as-judges, overlooking the open-ended, subjective nature of player experience. We introduce AAAWorld, a human-grounded benchmark of 1,001 games across 15 primary and 42 secondary genres. Our play-before-judge protocol pairs synchronized gameplay recordings and inputs with human ratings to measure Reference Attainment (RA), the percentage of quality achieved relative to the reference game. We propose an Efficient Elimination Evaluation (EEE) mechanism to facilitate game generation evaluation across Easy, Medium, and Hard tasks, plus a 15-task challenge comparing five harnesses and four-round feedback strategies. In the main study, certified annotators contributed 11,794 qualified evaluations over 979 playable versions across eight models and five harnesses. GPT-6 Astra achieves the highest RA in all three OpenCode tiers and outperforms Opus 5.5 on Easy and Medium despite lower Auto checklist scores. Multi-round analysis shows player feedback outperforms Reward-driven Self-Improvement (RSI) guided by Auto reports across both playability bottlenecks and overall experience. Our trained Game Reviewer Agent (GRA) produces scores closer to human judgments than those of the frozen baselines, with DEV/TEST mean absolute errors of 6.92/7.45 when scoring shared human replays (GRA-35B) and 7.58/7.85 when playing and scoring its own trajectories (GRA-GRPO-9B).
