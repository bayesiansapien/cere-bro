---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2611.40844
url: https://huggingface.co/papers/2611.40844
arxiv_url: https://arxiv.org/abs/2611.40844
date: 2026-12-11
---

# JARVIS-Bench: Benchmarking Personal Intelligence Agents on Long-Horizon Real-User Daily Traces

Personal intelligence agents aim to support users across daily-life tasks by learning their preferences, routines, needs, and emotional states from long-term interaction. They are expected to anticipate user needs, surface help proactively, and infer preferences a user has never explicitly articulated. Existing benchmarks for LLM personalization lack real user data spanning extended periods across various domains in real-world agentic settings, and typically reduce personalization to simplified tasks such as recommendation and fact retrieval. We introduce JARVIS-Bench, a new benchmark for evaluating personal intelligence agents, curated from real users' daily traces and augmented with synthetic trajectory expansions grounded in implicit-preference insights from surveys and structured personas. Specifically, JARVIS-Bench is built from participants who contributed 28 to 44 days of multimodal self-tracking logs, structured personas, and a 100-question implicit-preference survey spanning eight domains. JARVIS-Bench supports four downstream task surfaces: Implicit Preference Reasoning, Proactive Help Prediction, Emotion-Aware Modeling, and Cross-Domain Transfer, all consumed through a single uniform event iterator and evaluation pipeline with long-horizon user memory. We benchmark 54 LLMs from 11 model families (e.g., GPT, Claude, Gemini, Qwen, Grok) across a five-condition input ladder, ranging from no memory to lifelong memory. Results show that memory and model scaling improve personalization, yet current frontier models remain far from robust personal intelligence within the population covered by our dataset.
