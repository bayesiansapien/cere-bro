---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.28209
url: https://huggingface.co/papers/2612.28209
arxiv_url: https://arxiv.org/abs/2612.28209
date: 2026-12-23
---

# Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning

Language models can know a rule and how to use it, yet struggle to tell when it applies. We test this aspect of conditional knowledge across seven families of reasoning tasks. We pair problems where a familiar rule helps with similar ones where it leads to an error. Models judge whether to use the rule in one prompt and solve the problem in another. In six model-task pairs, models repeatedly misapplied a rule despite strong factual recall and high accuracy on control problems. Their median balanced accuracy in judging when to use the rule was just 56%. Steering one model reduced unnecessary unit conversions while preserving accuracy when conversion was needed. On short errands, however, steering reduced correct and incorrect recommendations to walk almost equally. Without testing both cases, we could have mistaken a shift in preference for better judgement.
