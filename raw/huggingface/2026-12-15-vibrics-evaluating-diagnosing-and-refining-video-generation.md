---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.12662
url: https://huggingface.co/papers/2612.12662
arxiv_url: https://arxiv.org/abs/2612.12662
date: 2026-12-15
---

# Vibrics: Evaluating, Diagnosing, and Refining Video Generation Pipelines

Evaluating video generation pipelines requires assessing both the quality of generated videos and how user requirements are preserved and realized across pipeline stages. Existing evaluators focus largely on final outputs, often overlooking fine-grained requirements and offering limited insight into pipeline failures. We introduce Vibrics, a unified framework that constructs request-specific rubrics from original requests and reference media and freezes them before examining candidates for scoring. A Judge Agent adaptively gathers evidence to assess criteria across rewritten prompts, available process traces, and generated videos. Video assessments yield Fulfillment (request satisfaction), Craft (visual quality), and their combined Utility. Informed by our analysis of human aesthetic preferences, the agent integrates criterion-level findings and audiovisual evidence into holistic judgments. Cross-stage assessments distinguish requirements lost during rewriting from those retained in the prompt but unrealized in the video. We construct Vibrics-Bench, crossing five prompt sources with five video generators across 240 open-ended requests covering 6,000 videos. Across 120 requests, Vibrics achieves 74.7% mean ordering accuracy against expert judgments. Human preferences extend beyond aggregate attribute ratings. Rubric-guided evaluation reduces repeated-score standard deviation from 0.48 to 0.13. Human and automatic evaluations reveal generator-dependent rewriting gains and larger average changes in Fulfillment than Craft. Finally, Vibrics-Refine uses criterion-level diagnoses to revise production plans and prompts, targeting unmet requirements while aiming to preserve successful elements. In five-way expert comparisons of regenerated videos, it achieves a first-place share of 54.4%, more than three times the 17.1% achieved by VISTA.
