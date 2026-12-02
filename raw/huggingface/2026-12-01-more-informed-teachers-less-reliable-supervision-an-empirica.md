---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.762960+00:00
arxiv_id: 2611.36826
url: https://huggingface.co/papers/2611.36826
arxiv_url: https://arxiv.org/abs/2611.36826
date: 2026-12-01
---

# More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation

On-policy distillation (OPD) trains a student by asking a teacher to score the student's own generated response. Privileged OPD additionally gives the teacher gold answers or supporting evidence, with the natural expectation that more information yields better supervision. Unlike supervised fine-tuning, however, OPD updates the student's sampled tokens rather than the teacher's answer. We uncover a counterintuitive phenomenon: a more informed teacher can produce less useful OPD supervision. Across three complete development sets and three seeds, adding gold evidence does not reliably improve OPD; on HotpotQA, it reduces F1 by 2.05 under otherwise matched conditions. We explain this reversal through reachability, projection, and compatibility. The more informed teacher selects correct responses more often yet can assign incompatible credit to their answer tokens. Matching the answer sequence scored by OPD and supervised fine-tuning contracts 93.8--99.3% of their layer-wise gradient-coherence gap across four datasets. Matched interventions show that reward rescaling alone is insufficient. Answer-space projection and answer-aware selection help only when they target the active bottleneck. Overall, the supervised sequence links teacher knowledge to student learning and determines whether privilege yields useful OPD updates.
