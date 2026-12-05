---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.03306
url: https://huggingface.co/papers/2612.03306
arxiv_url: https://arxiv.org/abs/2612.03306
date: 2026-12-04
---

# Rethinking Active Perception with Passive VLMs

Vision-language models (VLMs) excel at interpreting what they see, but the evidence a question needs is often out of view, e.g., inside a closed container or behind an occluding object. Active perception acquires such missing evidence, yet choosing an informative action requires anticipating a view not yet seen. This choice often comes from an exploration strategy developed separately from the model that interprets observations. We show that pretrained VLMs already know how to explore, and identify the conditions under which this capability approaches oracle-view accuracy. One frozen VLM selects camera and interaction commands and decides when to answer, without additional active perception training or an external exploration strategy. We elicit this capability by having the model state the evidence it needs, predict what an action will reveal, and review the resulting observation before choosing its next action. Across 17 tasks and 2,420 ESI-Bench questions, Qwen3.8-27B and Muse Glimmer-30B reach 72.8% and 68.3% average task accuracy, within 0.7 and 2.5 points of their oracle-view accuracies, and on held-out scenes Qwen exceeds the strongest of five exploration baselines by 11.2 points with fewer actions. This elicitation helps when the model reasons over it, raising Qwen's accuracy over the benchmark's original setup by 5.9 points with reasoning but only 0.5 points without it. Most remaining errors come from answering incorrectly despite sufficient evidence or stopping before acquiring it, not from running out of actions. On a physical mobile manipulator, Qwen answers 66.9% of 160 questions across eight tasks, against 24.4% from the initial view and 71.9% from oracle views captured by a human operator.
