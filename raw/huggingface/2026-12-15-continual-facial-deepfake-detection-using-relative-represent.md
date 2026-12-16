---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18270
url: https://huggingface.co/papers/2612.18270
arxiv_url: https://arxiv.org/abs/2612.18270
date: 2026-12-15
---

# Continual Facial Deepfake Detection Using Relative Representations

Facial deepfake detection is increasingly challenged by the rapid emergence of new generative models, whose artifacts may differ substantially from those observed during training. While existing detectors often achieve strong closed-set performance, adapting them to new forgery domains can cause catastrophic forgetting. In this work, we formulate facial image deepfake detection as a dataset-incremental learning problem, where the binary task remains fixed but the fake distribution changes over time, and previous synthetic samples are not stored or replayed. We propose CFD-RR, a Continual Facial Deepfake detection approach based on Relative Representations. CFD-RR keeps the backbone frozen, selects a fixed set of real facial anchors, and represents each image through its similarities to these anchors, enabling lightweight updates in which only a compact classifier is trained across sequential domains. We evaluate CFD-RR on HQFD, a novel facial deepfake benchmark, and on the established CDDB benchmark. Results show that CFD-RR achieves strong final AUC, reduces forgetting, and improves forward transfer compared with representative continual-learning baselines. Code at https://niccobiondi.github.io/projects/cfd-rr.
