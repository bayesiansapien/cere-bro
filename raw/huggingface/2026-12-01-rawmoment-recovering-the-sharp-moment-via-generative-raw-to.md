---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.770481+00:00
arxiv_id: 2611.35700
url: https://huggingface.co/papers/2611.35700
arxiv_url: https://arxiv.org/abs/2611.35700
date: 2026-12-01
---

# RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring

Jointly performing motion deblurring and image signal processing on RAW measurements is challenging. Progress is limited by insufficient scene, motion, and camera diversity in paired datasets, while existing methods have yet to fully exploit pretrained generative priors for this joint task. We present RawMoment, which brings together motion supervision from real videos and the visual knowledge of a pretrained text-to-image model. Our data construction separates natural motion collection from sensor simulation. Carefully screened video segments provide reliable sharp references and varied motion, while temporal integration and calibrated RAW rendering produce paired supervision under controllable acquisition conditions. This process also establishes RawMoment-Bench for evaluation on unseen source videos. To make the pretrained image prior usable for RAW restoration, we learn a sensor representation compatible with its RGB latent space and guide generation with spatial observations and physical acquisition parameters. Trained entirely on synthetic pairs, RawMoment generalizes to external real captures across cameras without camera-specific fine-tuning. Across RawMoment-Bench, RealBlur, and Magic8-Pro, it achieves superior perceptual quality, with an average relative MUSIQ improvement of 33.2% over the strongest competing method on each dataset. Code and dataset: https://github.com/script-Yang/rawmoment.
