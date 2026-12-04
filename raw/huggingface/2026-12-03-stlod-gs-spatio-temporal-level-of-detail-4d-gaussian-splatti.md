---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.125562+00:00
arxiv_id: 2612.03230
url: https://huggingface.co/papers/2612.03230
arxiv_url: https://arxiv.org/abs/2612.03230
date: 2026-12-03
---

# STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification

4D Gaussian Splatting (4DGS) synthesizes novel views of dynamic scenes in real time, but the Level-of-Detail (LoD) of its renderings is fixed to the spatio-temporal resolution of the training videos. In practice, however, users demand more than novel view synthesis, such as zooming into regions of interest or slowing playback down, which requires rendering views at spatio-temporal resolutions beyond those observed in training, without compromising the compact storage and real-time interactivity of 4DGS. Existing LoD-controllable GS methods address only the spatial axis of static scenes. They either filter detail away for distant views or store several pre-built levels, which increases storage and causes visible discontinuities between levels. To overcome these limitations, we propose STLoD-GS, a spatio-temporal LoD framework for 4DGS based on Test-Time Densification (TTD), which generates finer detail at test time instead of storing it. STLoD-GS builds on a hybrid 4DGS of implicit anchors and explicit Gaussians, which serve as its spatially and temporally extensible parts, respectively. Whenever a view is spatio-temporally magnified, a compact generator splits implicit Gaussians into finer children for spatial LoD, and a lightweight network predicts the position and velocity of each explicit Gaussian at unobserved times for temporal LoD. This Gaussian-wise TTD enables continuous spatio-temporal resolution control without heavy pre-cached detail or separately stored levels, and it also extrapolates robustly beyond the observed resolution. Experiments on five dynamic scene datasets show that STLoD-GS not only outperforms SOTA 4DGS methods but also provides spatio-temporal LoD when zooming in space and time with almost no extra storage. The code and project page: https://cmlab-korea.github.io/STLoD-GS.
