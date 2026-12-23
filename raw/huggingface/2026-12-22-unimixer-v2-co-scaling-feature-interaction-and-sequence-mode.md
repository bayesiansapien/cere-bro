---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34300
url: https://huggingface.co/papers/2612.34300
arxiv_url: https://arxiv.org/abs/2612.34300
date: 2026-12-22
---

# UniMixer-V2: Co-Scaling Feature Interaction and Sequence Modeling in Recommenders

Ranking models in recommender systems have long been developed along two major directions: feature interaction and sequence modeling. However, they have largely developed independently. This separation makes their joint optimization difficult. The feature interaction module cannot directly perceive the sequence modeling process. Meanwhile, the preceding sequence modeling module may not align with the subsequent feature interactions, which hinders the co-scaling of sequential behaviors and non-sequential features. In this work, using the advantages of UniMixer's unified theoretical framework, we propose UniMixer-V2, which includes a normalized UniMixer (nUniMixer) framework to relax the constraints on the global and local mixing matrices, an nUniMixer-Seq architecture to achieve the co-scaling of feature interaction and sequence modeling within a single module, and a UI-nUniMixer-Seq architecture to share the user-side computation. UniMixer-V2 achieves substantial improvements in both scaling efficiency and performance, where a Dual-Axis Heterogeneous Mixer (DAHM) module is developed to achieve global element-wise feature mixing. Compared with nUniMixer-Seq, UI-nUniMixer-Seq achieves 4-5x higher queries per second (QPS) per machine during online inference serving. Extensive offline and online experiments across diverse tasks and application scenarios demonstrate the superior scalability of UniMixer-V2. In the advertising delivery scenario on Kuaishou, nUniMixer achieves cumulative active days +4.775% without requiring additional GPUs for inference, and in the push notification scenario, nUniMixer-Seq achieves daily active users (DAU) +0.063% with inference resource consumption increasing by only 9%, respectively.
