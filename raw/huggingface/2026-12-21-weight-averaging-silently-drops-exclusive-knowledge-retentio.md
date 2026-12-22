---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.30467
url: https://huggingface.co/papers/2612.30467
arxiv_url: https://arxiv.org/abs/2612.30467
date: 2026-12-21
---

# Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging

Does weight averaging of fine-tuned language models genuinely combine each parent's specialized knowledge, or does it preserve shared capabilities while quietly erasing branch-exclusive facts? We investigate this retention asymmetry, where flat loss barriers and strong overall scores mask selective forgetting: a merged Llama-3-8B checkpoint beats both parents on aggregate candidate-strip accuracy while losing 33-49% of parent-exclusive items. We introduce MergeWorld, a controlled environment with exact fact-level provenance, paired with controlled OLMo-2-1B interventions and five 1.5B-8B fine-tuned merges. Across controlled and real merges, we uncover pervasive Silent Exclusive-Fact Loss: equal-weight averaging retains only 29-47% of branch-exclusive facts in MergeWorld, a selective drop that aggregate storing-parent loss cannot quantify or localize, whereas thresholded per-fact ΔNLL screens individual lost facts. Fixed-setting TIES fails to rescue concentrated facts post hoc, yet pre-merge training obeys an Allocation Law: splitting a fixed per-fact exposure budget equally across branches lifts MergeWorld retention from 23-29% to 69-98% and OLMo-2-1B retention by +28 to +32 percentage points. Mechanistic tests show that weight dilution and drift interference erode singly-stored facts, while concave single-branch dose response converts split exposures into dilution-resistant dual-branch storage. Overall, weight averaging acts as a consensus filter that favors shared capabilities over unique facts, requiring pre-merge exposure allocation when training is controllable and scale-invariant, fact-level auditing on fixed checkpoints.
