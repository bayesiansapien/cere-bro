---
source: farmer/huggingface
farmed: 2026-12-02T12:00:32.770743+00:00
arxiv_id: 2611.35787
url: https://huggingface.co/papers/2611.35787
arxiv_url: https://arxiv.org/abs/2611.35787
date: 2026-12-01
---

# Latent Prior GANs: Adversarial Learning for Targeted Generation-Time Decoder Finetuning

Modern latent generative models learn strong generative structure through stable, non-adversarial training objectives in their latent generators. Their success changes a key premise of adversarial generation: this structure need no longer be learned from scratch through adversarial optimization, but can instead be inherited from a pretrained model. We refer to this inherited generative structure, comprising the learned generation-time latent distribution and pretrained latent-to-image decoding knowledge, as the latent prior. We introduce Latent Prior GANs (LP-GANs), which repurpose adversarial learning from discovering generative structure to targeted generation-time decoder finetuning. LP-GANs freezes the pretrained latent generator and adversarially optimizes its decoder on generation-time latents, directly correcting the decoder train-generation mismatch: conventional decoders are optimized on reconstruction latents but deployed on generated latents. The reconstruction and perceptual losses require paired images, which generated latents do not provide, so we construct intermediate latents that still correspond to a real image. We show that across four latent generators of varying size, five epochs of adversarial adaptation are enough to improve generation quality over the pretrained model. We hope this makes adversarial training cheaper when strong pretrained models are already available.
