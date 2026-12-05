---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.06280
url: https://huggingface.co/papers/2612.06280
arxiv_url: https://arxiv.org/abs/2612.06280
date: 2026-12-04
---

# IPE: Inverse Physics Engine for Video

We present IPE (Inverse Physics Engine), a feed-forward network that recovers pixel-aligned dense maps of motion-governing physical properties directly from real videos without fitting a simulator to each scene. While static visual cues merely bound an attribute within a plausible interval, pinpointing its exact value requires analyzing how that attribute shapes object dynamics across frames. Accordingly, IPE formulates estimation via Bayesian fusion in a shared latent space, computing the per-cell product of an appearance prior and a kinematic likelihood to yield a dense posterior. To ensure the kinematic likelihood extracts physical properties exclusively from motion, we introduce counterfactual mid-training, which adapts a pretrained video generator on counterfactual groups of simulated clips sharing an identical initial frame while varying a single attribute. Because both the appearance prior and the kinematic likelihood predict their own variance, the resulting posterior naturally weights each cue by its precision and handles scenes both with and without physical interaction. IPE outperforms the strongest closed-source baseline GPT-6 Astra across most real-world video benchmarks.
