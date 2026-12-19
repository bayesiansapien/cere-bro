---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.25928
url: https://huggingface.co/papers/2612.25928
arxiv_url: https://arxiv.org/abs/2612.25928
date: 2026-12-18
---

# Codar-Bio-Bench: Evaluating Autonomous Agents on Open-Ended Bioinformatics Studies with Evidence-Grounded Multimodal Scoring

In open-ended bioinformatics research, several analyses can support defensible conclusions. Evaluating an autonomous agent therefore requires assessing how it justifies its claims, even when no single reference answer exists. We introduce Codar-Bio-Bench, a benchmark of 20 studies on public datasets (0.39 MB-16.4 GB). Agents choose and execute an analysis in a sandbox, then submit a report, figures, and source tables. A multimodal judge assesses the research and checks plots against their sources. Code aggregates grades across 347 research criteria and 62 figure units, applies error caps, and verifies quotations from execution logs. We report process scores and resource use separately. Across 15 configurations (300 runs), the spread in mean scores is 34.61 points for eight agents on DeepSeek-V4.1-Flash-1017 (44.70-79.32) and 34.68 for eight models in Codar (57.09-91.76), using unrounded means. Of 160 runs in the model comparison, 120 score at least 70, but only 95 also meet the validation requirements for a strict pass. Across agents, reproducibility trails question framing by 46.9 percentage points on average, and figure legibility trails chart selection by 29.4 percentage points. Aggregate scores alone cannot establish whether an agent performed the required validation checks.
