---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.047632+00:00
arxiv_id: 2612.00794
url: https://huggingface.co/papers/2612.00794
arxiv_url: https://arxiv.org/abs/2612.00794
date: 2026-12-07
---

# ProxyCam: Extreme-View Video Reshooting with Proxy Representation

We propose ProxyCam, a proxy-conditioned framework for video reshooting under extreme viewpoint changes. This requires accurately inferring how scene content appears from a new viewpoint and synthesizing previously unseen regions while preserving consistency with the source video. Existing camera-conditioned methods struggle to infer target-view structure from ambiguous geometric cues, while reconstruction-based methods provide insufficient guidance in regions missing from the recovered geometry. We find that coarse proxies composed of basic 3D primitives provide sufficient structural and motion guidance to reposition source content in target views and consistently synthesize previously unseen regions, without requiring detailed scene reconstruction. We use an off-the-shelf multimodal large language model to construct animated proxies from the source video, and render them along the source and target camera trajectories. To support training, we construct a proxy dataset pairing source and target proxy videos with their corresponding videos. We then fine-tune a pretrained video model with LoRA on this dataset to establish associations between source content and target views, even under extreme viewpoint changes. Extensive experiments demonstrate that ProxyCam generates faithful extreme-view videos with significantly more accurate camera control than existing methods. We further analyze how proxy simplification and perturbation affect camera control, and demonstrate how proxy completion controls the content of newly revealed regions.
