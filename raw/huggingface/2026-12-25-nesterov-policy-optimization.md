---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.41057
url: https://huggingface.co/papers/2612.41057
arxiv_url: https://arxiv.org/abs/2612.41057
date: 2026-12-25
---

# Nesterov Policy Optimization

Reinforcement learning (RL) with verifiable rewards substantially improves the reasoning ability of large language models (LLMs), yet realistic off-policy training, characterized by asynchronous rollouts, policy staleness, and training-inference mismatch, exposes a sharp trade-off between advancing task-specific capability and preserving general capability (measured by perplexity on general pre-training text). In this regime, widely used algorithms such as GRPO and Score Centering variants suffer severe instability: task accuracy collapses while general-text perplexity drifts substantially. To maximize task-specific gains while keeping general capability intact, we propose Nesterov Policy Optimization (NPO), an off-policy RL algorithm derived from Policy Mirror Descent with a Nesterov-updated anchor policy. This anchor uses slow parameter averaging to damp short-term drift and lookahead to track the current policy. By regularizing updates toward this moving anchor, our ratio-free mirror-descent objective stabilizes learning from stale, mismatched rollouts. Across reasoning and multi-environment agentic RL benchmarks under FP4 asynchronous training, NPO prevents collapse, substantially improves task accuracy over strong off-policy baselines, and keeps general-text perplexity close to the base model, offering a simple, principled path to high-reward, low-forgetting LLM RL in realistic off-policy settings. Code is available at https://github.com/callsys/NPO.
