---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.11711
url: https://huggingface.co/papers/2612.11711
arxiv_url: https://arxiv.org/abs/2612.11711
date: 2026-12-10
---

# Action Decision Models for Computer Use

Choosing a plausible action does not guarantee progress toward a computer-use task. We introduce Action Decision Models (ADMs), which learn action preferences reusable for both test-time scaling and actor improvement. A teacher uses privileged lookahead to compare short continuations of competing actions; a student learns these preferences from the current observation and interaction history alone. Across three web benchmarks, ADM-based decisions improve mean task success by over 5% with local browsers and 7.2%% under stealth browsers, including about 10%% on WebVoyager. Qwen3.5-9B SFT with ADM reaches 60.1%% success on OSWorld-Verified. A compact 4M-parameter head matches the 4B decoder's web success with about 40%% fewer system FLOPs. Reusing the preferences for actor learning improves success by 5.7%% through offline preference training and by up to 8% over outcome-only baselines in online RL on Online-Mind2Web.
