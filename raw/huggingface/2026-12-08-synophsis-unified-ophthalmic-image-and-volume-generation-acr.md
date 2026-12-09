---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10113
url: https://huggingface.co/papers/2612.10113
arxiv_url: https://arxiv.org/abs/2612.10113
date: 2026-12-08
---

# SynOphsis: Unified Ophthalmic Image and Volume Generation Across Modalities and Dimensions

An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it. Clinicians often read several of these images together. However, existing generative models handle one modality or dimensionality at a time, and none generates a volume together with its en-face image. We present SynOphsis, a unified ophthalmic generative model built on a joint token space for 2D images and 3D volumes. Shape-specific patch embedders place the latents of one frozen autoencoder on a common token grid, so a single stochastic-interpolant transformer denoises a volume and its en-face image as one self-attention sequence. Conditioning is thus a mask over this sequence, so any subset of the images can condition the others. One checkpoint therefore covers eleven 2D modalities, three volume protocols, completion from sparse observations, and generation conditioned on a paired image, modality and device. In contrast, each conditioning baseline carries a module built for one task family. On the tasks these baselines support, SynOphsis keeps their volumetric reconstruction accuracy, and joint tokenization adds under 0.01% of the parameters. Our SiT-based 3D-aware architecture also improves volume generation, and given the same observed B-scans, SynOphsis exceeds the retrained 3D latent diffusion baseline by 3.39 dB PSNR on average. On held-out internal OCT volumes, SynOphsis lowers FVD from that baseline's 56.2 to 32.9, near the real-data floor of 29.5. A volume and en-face image that SynOphsis generates together show the same eye, matching through their vessels with AUROC 0.896, against 0.973 for acquired pairs. A disease classifier trained only on SynOphsis volumes matches one trained on as many acquired volumes in five of six evaluations. Adding SynOphsis volumes raises the classifier's internal AUROC from about 0.59 to 0.76-0.83 when acquired volumes are scarce.
