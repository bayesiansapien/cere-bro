---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.657808+00:00
arxiv_id: 2611.36444
url: https://huggingface.co/papers/2611.36444
arxiv_url: https://arxiv.org/abs/2611.36444
date: 2026-12-01
---

# Beyond Hierarchical Alignment: Distilling Teacher Diversity for Brain Visual Decoding

Brain decoding typically aligns neural recordings with features from a pretrained vision model. To enrich this target, prior work aligns brain signals to multiple layers of a model, mirroring the visual hierarchy, or fuses features from several models. Both, however, distill into a single target space, whose similarity geometry need not retain the complementary structure that each teacher captures. We introduce BHA (Beyond Hierarchical Alignment) to learn shared brain-visual alignment while composing predictions across distinct visual spaces. BHA jointly learns the brain encoder and the fused visual target, allowing visual supervision to adapt to brain signals. To retain each teacher's structure, teacher-specific readouts additionally predict each teacher's own space. Learned weights compose their matching scores with the shared score, allowing complementary notions of visual similarity to contribute to retrieval. The same brain representation also drives reconstruction through semantic and spatial adapters into a pretrained generator. BHA improves within-subject retrieval on EEG and MEG, with gains persisting under reduced EEG training data. To examine what distinct visual spaces contribute, we analyze the learned representations and their matching behavior. Experts can assign opposing contributions to the same image regions, while learned model neurons exhibit semantic selectivity. These findings suggest that shared alignment can support distinct visual matching functions that can be composed for brain decoding.
