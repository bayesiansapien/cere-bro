---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.655868+00:00
arxiv_id: 2611.41412
url: https://huggingface.co/papers/2611.41412
arxiv_url: https://arxiv.org/abs/2611.41412
date: 2026-12-01
---

# Less Is More: Semantic Curation of Earth Observation Data for Self-Supervised Learning

Earth-observation (EO) foundation models are pretrained on large satellite archives with substantial spatial redundancy. While these archives are often sampled using hand-designed geographic and metadata-based rules, they are rarely curated semantically, despite the success of this approach in computer vision. We investigate the impact of data curation on self-supervised EO pretraining and introduce GeoSelect, a simple, training-free semantic curation method tailored to EO. In a single pass over the features of a frozen EO foundation model, GeoSelect selects a fixed-size subset that promotes both global diversity, across observations, and local diversity, within each observation, measured from its patch features. To evaluate curation independently of the pretrained representation used for selection, we establish a common protocol in which a new model is pretrained from scratch on each selected subset and evaluated by linear probing across an array of classification and segmentation benchmarks. On the global Sentinel-2 Major-TOM archive, pretraining on only 1% of the data improves mean performance by +2.4 points in classification and +2.2 mIoU in segmentation, outperforming geographic, metadata-based, and standard semantic curation baselines. These gains persist across curation budgets and SSL objectives, and extend across sensing modalities. GeoSelect also generalizes to the multi-temporal archive S2-NAIP, where it also retains its performance with only 1% of the data. Our results show that semantic curation can improve EO representation quality while reducing the pretraining archive by two orders of magnitude. The curation pipeline and curated subsets are available at https://github.com/gastruc/GeoSelect.
