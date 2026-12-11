---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.15352
url: https://huggingface.co/papers/2612.15352
arxiv_url: https://arxiv.org/abs/2612.15352
date: 2026-12-10
---

# Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work

Large language models (LLMs) are increasingly deployed as robot-use agents that directly control physical robots. However, most existing embodied benchmarks evaluate only isolated tasks, neglecting continual human interaction, persistent physical state, and cross-day self-improvement.
  To address this gap, we introduce Robot Daily Exam (RDE), a benchmark in which an agent works 10 consecutive workdays in each of six realistic workplaces: Home, Office, Hospital, Library, Restaurant, and Supermarket. Each workplace includes a stateful user simulator that models daily routines and human-robot collaboration. Agents must operate continuously across workdays and distill interactive feedback into reusable workspace notes and control code, which tests their ability to self-improve in physical environments.
  We evaluate frontier multimodal large language models (MLLMs) using the same Codex harness. Our main findings are threefold: (1) In the low-level motor-only (motors) mode, GPT-6.2 Astra (31.7%) and GPT-6.2 Sol (31.5%) substantially outperform all other models (0.3%-6.6%), and the top five models all achieve positive cross-day gains (+1.9%-6.1%). (2) Cross-day memory yields consistent improvements across model tiers (+13.2%); keeping workplace constraints as hidden context lowers Day 1 scores relative to upfront disclosure, but interactive feedback drives richer workspace accumulation, and hidden context overtakes disclosed context on Days 6-10. (3) Using the user simulator as a verifier closely tracks physical verification in overall model rankings, yet systematically overestimates subtask completion, underscoring the need to decouple dialogue feedback from physical verification.
