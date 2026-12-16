---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18226
url: https://huggingface.co/papers/2612.18226
arxiv_url: https://arxiv.org/abs/2612.18226
date: 2026-12-15
---

# CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information

World models help large language model agents anticipate action outcomes, but are mostly trained to reproduce the real next observation. When guiding agent decisions, however, such exact predictions waste world-model capacity on irrelevant details that can also bury what the agent needs. We propose CoWISE, which learns the content and form of world-model predictions from the agent's task outcome. A cold start teaches the world model diverse text and code forms. During joint training, the agent keeps or revises each action based on world-model predictions, so the task outcome selects those that help the agent succeed. Unlike prior joint training, where the world model still reproduces the environment and gains only more training data from the improving agent, CoWISE lets it adapt what it expresses as the agent's abilities change. Since both roles share one backbone, the agent in turn internalizes the world model's abilities: beyond anticipating action outcomes, it also learns to locate important world information in real observations. With only 7B and 9B backbones, CoWISE outperforms all baselines and many frontier API-called models on four benchmarks. Analyses confirm both effects: the agent performs well alone and under noisy observations, and the world model's preferred forms vary across tasks but remain consistent across backbones, showing that task outcome indeed shapes them.
