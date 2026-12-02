---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.764415+00:00
arxiv_id: 2611.35321
url: https://huggingface.co/papers/2611.35321
arxiv_url: https://arxiv.org/abs/2611.35321
date: 2026-12-01
---

# Verifying Visual Claims Step by Step for On-Policy Distillation

On-policy distillation (OPD) for vision-language reasoning can transfer a teacher's visual errors to the student. When the teacher misidentifies an object attribute, misinterprets a spatial relation, or misreads a scene, the resulting erroneous claims can become supervision targets for the student's intermediate reasoning steps. Existing vision-based OPD methods reweight or redirect the distillation signal toward image content, leaving individual visual claims in the teacher's reasoning unverified. We propose Visual Verification for On-Policy Distillation (VV-OPD), which checks whether the image supports the visual claims made at each step of the teacher's reasoning. VV-OPD uses the verification results to construct contrastive pairs that train the student policy to favor reasoning steps grounded in visual evidence. Across eight benchmarks, VV-OPD improves over OPD by 6.86 points on mathematical reasoning and 4.37 points on general multimodal reasoning, while reducing step-level visual evidence errors by 3.34 and 2.34 points, respectively. Our findings suggest that step-level visual verification can make distillation more reliable by reducing the propagation of teacher errors while improving the student's final-answer accuracy.
