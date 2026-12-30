---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44518
url: https://huggingface.co/papers/2612.44518
arxiv_url: https://arxiv.org/abs/2612.44518
date: 2026-12-29
---

# CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback

An executable world model is a program that simulates how an environment responds to actions, so that a planner can use it to act. We train small open models to write such programs from a short log of random play, but standard fine-tuning and reinforcement learning fall short for three reasons. First, exact replay of the log favors shortcut programs that ignore rare interactions such as picking up a key. Second, reinforcement learning improves the prediction of state changes but harms the prediction of rewards, which random play rarely reveals. Third, more accurate transition prediction does not mean better planning. We propose CodeWM-RL, which trains each part of the program with the signal that can teach it: a replay reward that weighs rare interactions equally, the fine-tuned model without RL for rewards, and selection by usefulness to the planner. With Qwen3.5-4B, CodeWM-RL raises held-out test success over fine-tuning from 36.3% to 44.2% and success across all 33 environments from 31.8% to 47.7%, more than doubling test-time search at equal budget. The gains carry over to Llama-3.1-8B and compound with reasoning on Qwen3.5-9B, which reaches 64.0% on the test set, matching or exceeding zero-shot DeepSeek-V3 671B, and 88.5% on nine unseen tasks.
