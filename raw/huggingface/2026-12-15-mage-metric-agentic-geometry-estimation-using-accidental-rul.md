---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.17342
url: https://huggingface.co/papers/2612.17342
arxiv_url: https://arxiv.org/abs/2612.17342
date: 2026-12-15
---

# MAGE: Metric Agentic Geometry Estimation using Accidental Rulers

Modern geometry estimation models can reliably recover relative scene geometry from an image or video, but often struggle to accurately estimate its metric scale. Learning to estimate scale accurately requires large amounts of real-world data, which are difficult to collect outside of controlled indoor environments or driving vehicles. As a result, current metric depth estimators rely heavily on synthetic datasets or narrow sensor domains, causing severe generalization errors when applied to arbitrary and unconstrained real-world inputs. In this work, we unlock vast quantities of in-the-wild supervision by leveraging accidental rulers - objects present in images and videos, whose physical dimensions are known or can be found on the Internet. To utilize these cues, we introduce an agentic pipeline that automatically identifies these rulers, retrieves their physical size distributions, and uses them as scale references to convert relative geometry into accurate metric depth. Using this pipeline, we curate a diverse metric depth dataset of 100K frames derived from 2.3 million video clips, and use it to train a monocular metric depth model. Our model outperforms existing state-of-the-art baselines, reducing average absolute relative error by 24.2% on standard metric depth benchmarks across a varied collection of indoor and outdoor datasets, demonstrating that our agentic data curation pipeline offers a highly effective approach to obtaining scalable 3D vision training data grounded in real-world metric scale.
