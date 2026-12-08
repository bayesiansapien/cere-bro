---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.040540+00:00
arxiv_id: 2612.05000
url: https://huggingface.co/papers/2612.05000
arxiv_url: https://arxiv.org/abs/2612.05000
date: 2026-12-07
---

# EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars

Although existing streaming avatar methods support continuous audio-visual generation, they still face challenges in applications such as e-commerce advertising. These applications require avatars to switch between reference subjects and faithfully reproduce them when revisited, while maintaining avatar and background consistency. However, reference subject information may be lost as temporal context evolves, and its use during generation may unintentionally alter the avatar or background, leading to long-horizon inconsistency. To address these challenges, we propose EasySwitch, which decouples persistent reference storage from content-dependent reference use. Specifically, we design a persistent reference memory that retains semantic and appearance features by reference ID across video chunks. Meanwhile, we introduce a content-adaptive reference modulator that selectively fuses these features according to the content being generated. We construct EasySwitch-bench to evaluate reference switching and revisiting. Experiments on this benchmark and two public datasets show improved reference fidelity, avatar similarity, and visual quality over the evaluated baselines. Our code will be made publicly available.
