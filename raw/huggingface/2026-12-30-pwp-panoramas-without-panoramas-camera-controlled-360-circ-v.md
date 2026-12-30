---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.46997
url: https://huggingface.co/papers/2612.46997
arxiv_url: https://arxiv.org/abs/2612.46997
date: 2026-12-30
---

# PwP: Panoramas without Panoramas: Camera-Controlled 360^circ Video from Any View via Perspective-Only Adaptation

Though diffusion models can generate 360^circ equirectangular projection (ERP) videos, adapting them to specific target domains, such as driving scenes, remains challenging due to the scarcity of 360^circ ERP videos in such domains, whereas calibrated perspective multi-view videos are abundant. We introduce PwP, a two-stage framework for 360^circ video generation that adapts to a target domain without complete target-domain panoramas. Stage I learns a panoramic prior from curated general-domain 360^circ videos and trains the model to generate complete ERP videos from partial initial observations with camera control. Stage II adapts this prior with target-domain perspective multi-view videos only. PwP accepts diverse initial observations at inference, from a single perspective view to a full ERP, and generates a full 360^circ ERP video. Extensive experiments show that PwP attains the state of the art compared with prior 360^circ video generation on either target-domain or general-domain evaluation with explicit performance gain at nearly all metrics, showing our framework successfully adapts 360^circ generation to the target driving domain using only its perspective videos. Video results are on our project page: https://pwp-360.github.io/
