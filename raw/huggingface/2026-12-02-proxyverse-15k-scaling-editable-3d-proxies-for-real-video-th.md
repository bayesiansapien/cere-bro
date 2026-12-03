---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.36315
url: https://huggingface.co/papers/2611.36315
arxiv_url: https://arxiv.org/abs/2611.36315
date: 2026-12-02
---

# ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation

We introduce ProxyVerse-15K, which pairs 14,923 real-video clips (112.0 hours) across driving, outdoor walking and indoor egocentric domains with frame-aligned proxies, compact 4D scenes of typed primitives, posed object and human templates, and a camera path, renderable from new views and editable object by object. To build them at scale, we propose harness distillation: on a gold subset, whose proxies are verified against the video, a strong multimodal model performs human-guided recursive self-improvement through a render-compare-diagnose-edit-verify loop, and generalizable improvements are consolidated into a harness of detectors, repairs, narrow visual questions, layer modules and templates that open models run on the remaining clips without task-specific training. In proxy-to-video, removing proxy control reduces PSNR by 3.5-5.2 dB across the three domains, and with the same proxy our multi-domain baseline has higher PSNR than a much larger commercial video model in every domain. For the new inverse video-to-proxy task, a feed-forward baseline predicts typed 3D objects and trajectories, ground and static structure from posed video; trained on automated proxies and evaluated against gold, it improves driving and outdoor object prediction over a released monocular 3D detector. Proxy edits transfer object, motion and camera changes to the generated video. We will release the videos, proxies, renderings, harness code and baselines. Project page: https://garfield-kh.github.io/ProxyVerse/
