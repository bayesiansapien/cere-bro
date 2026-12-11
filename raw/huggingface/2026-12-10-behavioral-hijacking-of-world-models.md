---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.04135
url: https://huggingface.co/papers/2612.04135
arxiv_url: https://arxiv.org/abs/2612.04135
date: 2026-12-10
---

# Behavioral Hijacking of World Models

Video-generative world models have demonstrated remarkable capabilities in synthesizing realistic and physically plausible videos. Yet they can generate visually coherent futures that deviate from the conditioning instructions or control actions. We study targeted behavioral hijacking, in which an attacker exploits this vulnerability by altering only the initial observation with an imperceptible perturbation to induce an attacker-specified behavior, while the model weights and the original instruction or action sequence remain unchanged. We propose SPiCA (Semantic-Pixel Cascaded Attack), a two-stage framework that aligns semantic responses and denoiser predictions with the target behavior, followed by adversarial input synthesis. We also introduce BHBench, a benchmark of 78 paired source-target behaviors spanning language-conditioned robotic manipulation and action-conditioned gaming. SPiCA achieves targeted success rates of 76.9% on ViDAR and 89.7% on ForgeWM, and 71.8% on ViDAR when generated videos are executed in simulation through a frozen inverse-dynamics model. On ViDAR, it exceeds the strongest baseline, VPH, by 41.0 percentage points while reducing input mean squared error by 99.4%, despite imposing no norm constraint. The attacks transfer weakly to a further-trained derivative model, and input resizing suppresses them, although resizing-aware optimization partially restores their attack effectiveness. These results identify the initial observation as a security-critical interface of world models, even when model weights and task conditions are protected.
