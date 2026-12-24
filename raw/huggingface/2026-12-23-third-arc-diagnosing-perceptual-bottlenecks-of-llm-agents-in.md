---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.30616
url: https://huggingface.co/papers/2612.30616
arxiv_url: https://arxiv.org/abs/2612.30616
date: 2026-12-23
---

# THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules

We introduce THIRD-ARC, a framework for evaluating LLM agents' perception via their action-selection reports, using textual integer-grid observations in ARC-AGI-3, which is a benchmark of interactive games with unknown rules, controls, and goals. It automatically labels screen changes and uses an LLM judge to compare them with agents' reports, identifying omissions, inaccurate descriptions, and unsupported claims; it evaluates what agents write, not their internal states. Across four models, errors vary by model and change type; even explicitly reported changes are sometimes misdescribed. To test whether detected errors hinder progress, we resume execution from identical states and histories, with and without a message describing a selected unreported or misreported change. The intervention improves reporting accuracy for the selected changes and increases aggregate level attainment in both Qwen3.8-Max and Opus5, consistent with the diagnosed errors having limited progress at some of the tested points. Code and data are available at https://github.com/third-intelligence/THIRD-ARC.
