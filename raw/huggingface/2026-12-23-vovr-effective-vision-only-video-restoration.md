---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.37737
url: https://huggingface.co/papers/2612.37737
arxiv_url: https://arxiv.org/abs/2612.37737
date: 2026-12-23
---

# VOVR: Effective Vision-Only Video Restoration

Most existing generative video super-resolution (VSR) or video restoration (VR) methods are adapted from text-to-image (T2I) or text-to-video (T2V) diffusion models pretrained on large-scale text-visual data. However, these models often suffer from issues of temporal consistency (e.g., T2I-based methods) or detail synthesis (e.g., T2V-based methods). In addition, the synthesis-oriented nature of the T2I or T2V backbones, even finetuned on low-quality (LQ) and high-quality (HQ) paired data, can make it difficult to keep generated details faithfully constrained by the observed input. We investigate whether training a generative VR model purely on visual data offers an effective alternative to adapting these T2I/T2V backbones, and propose VOVR, a native Vision-Only Video Restoration model. We first train a bidirectional video autoencoder (AE) to capture temporal context, reducing latent ambiguity and improving fine-detail reconstruction. Then, we extract visual features and motion cues from LQ videos using pretrained vision encoders (e.g., DINOv2) and optical flow networks, and use them as visually grounded conditions to guide the diffusion transformer (DiT), anchoring the generation to the LQ input for detail-rich and temporally coherent restoration. Extensive experiments demonstrate that VOVR achieves strong video quality compared with state-of-the-art generative VSR/VR methods, restoring rich spatial details with temporal coherence, all with one-step inference. Code can be found at https://github.com/PolyU-VCLab/VOVR.
