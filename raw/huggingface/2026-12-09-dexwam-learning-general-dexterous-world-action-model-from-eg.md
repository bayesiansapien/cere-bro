---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.09718
url: https://huggingface.co/papers/2612.09718
arxiv_url: https://arxiv.org/abs/2612.09718
date: 2026-12-09
---

# DexWAM: Learning General Dexterous World Action Model from Egocentric Human Data

Learning generalist dexterous policies requires large and diverse manipulation data, yet collecting real-robot demonstrations at scale remains expensive and difficult. In contrast, egocentric human demonstrations offer a scalable source of supervision, but are often noisy and suboptimal for dexterous robot learning. To address this issue, we develop an efficient data curation pipeline that transforms raw human data into high-quality dexterous manipulation demonstrations through filtering, retargeting, alignment and hierarchical language annotation. Building on this dataset, we present DexWAM, a general world action model pretrained on over 50K hours of egocentric human data within a unified representation space and fine-tuned for downstream dexterous robot control. We further introduce post-training strategies, including multi-view adaptation, random wrist-view dropout, and training-time RTC, to reduce the observation mismatch and enable smooth real-time execution. Extensive experiments on diverse in-domain and out-of-domain tasks show that DexWAM consistently outperforms strong baselines and generalizes well to unseen scenes. Our results validate the effectiveness of large-scale egocentric human pre-training for learning generalist dexterous robot policies with limited robot supervision.
