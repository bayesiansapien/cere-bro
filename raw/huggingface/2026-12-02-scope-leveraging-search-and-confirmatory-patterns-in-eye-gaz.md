---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.00189
url: https://huggingface.co/papers/2612.00189
arxiv_url: https://arxiv.org/abs/2612.00189
date: 2026-12-02
---

# SCoPE: Leveraging Search and Confirmatory Patterns in Eye-Gaze Improves Gaze-Guided Medical Image Analysis

Image-based medical diagnosis involves distinct phases of visual attention, including exploratory search for potential abnormalities and focused inspection of diagnostic evidence. Despite their distinct visual characteristics, existing gaze prediction models do not explicitly distinguish between these phases. We introduce SCoPE, a finding-conditioned gaze predictor that models the distinct spatial characteristics of search and confirmation through phase-aware fixation history and specialized prediction heads, while text-conditioned evidence grounding guides confirmatory fixations toward finding-relevant regions. To enable such phase-aware supervision, we derive the Evidence-Grounded Gaze (EGG) benchmark, which distinguishes exploratory search from evidence confirmation in radiologist scanpaths. SCoPE outperforms existing gaze predictors in scanpath similarity and evidence-region recall. By combining exploratory search with finding-specific evidence confirmation, its predicted scanpaths can provide structured gaze guidance for downstream medical image analysis without requiring recorded eye tracking data on target datasets. Replacing conventional sentence-aligned radiologist gaze with these predictions improves performance across three downstream tasks, raising abnormality localization IoU from 12.04% to 21.01%, CT slice prioritization Hit@10 from 51.57% to 58.19%, and modestly improving zero-shot classification macro F1 from 56.99% to 57.63%. Project page: https://michaelgloeckler.github.io/scope/
