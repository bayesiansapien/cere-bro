---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.123140+00:00
arxiv_id: 2612.02632
url: https://huggingface.co/papers/2612.02632
arxiv_url: https://arxiv.org/abs/2612.02632
date: 2026-12-03
---

# fwDiT: Boosting Diffusion Transformers with Cross-Step Feature Forwarding

Diffusion transformers (DiTs) dominate visual generation, yet they still rely on guidance to produce high-quality samples, which comes with its own drawbacks. We identify an overlooked bottleneck in the sampling process: each step computes rich internal features, yet consecutive steps communicate only through the much lower-dimensional sample space. We propose fwDiT, which forwards late-layer features from one sampling step to the next: a trainable projector maps them to forwarded features that are added to the model's input, and a LoRA adapter on the frozen pre-trained model learns to use them. Remarkably, about two epochs of fine-tuning suffice to reduce the unguided ImageNet 256x256 FID of SiT-XL/2 from 8.67 to 1.74 and that of REPA from 6.00 to 1.36, outperforming the pre-trained models with classifier-free guidance (CFG) at a matched sampling budget. Even shorter fine-tuning is effective: a single epoch allows SiT-L/2 to outperform the larger and longer-trained SiT-XL/2, and about half an hour on a single GPU more than halves the unguided FID of SiT-XL/2. Interestingly, we find that the forwarded features alone, without the adapter trained to process them, dramatically improve the pre-trained model. We further propose two inference-time knobs specific to our framework: adapter scaling, which controls the adapter's influence, and feature-space CFG (F-CFG), which amplifies the condition-specific component of the forwarded features. We study their behavior and use them to further improve results, e.g., to 1.30 FID on REPA. Beyond its strong performance and cheap adaptation, fwDiT opens the door to studying information pathways in feature space to further improve DiTs. Project page: https://danielgilo.github.io/fwdit/
