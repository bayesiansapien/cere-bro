---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.654132+00:00
arxiv_id: 2611.41803
url: https://huggingface.co/papers/2611.41803
arxiv_url: https://arxiv.org/abs/2611.41803
date: 2026-12-01
---

# Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors

Videos offer a scalable source of whole-body human-object interactions, yet visually coherent trajectories recovered from them do not guarantee successful physical execution. This gap is especially acute for articulated objects, where a humanoid must sustain contact with the correct moving link and coordinate its whole body to drive the passive joint. We present Art2Sim, a complete video-to-physics pipeline that turns monocular interaction videos paired with articulated assets into physically executable humanoid skills. Contact-Aware Articulated Reconstruction tracks the articulation at the trajectory level and aligns the arm and hand with the moving link using vision-language contact cues and a grasp prior on the link surface. It recovers more accurate hand-link contact and smoother motion than prior articulated HOI reconstruction methods, while optimizing nearly 10 times faster on generated videos. Articulation-Guided Physics Refinement then learns a residual policy on top of a frozen pretrained whole-body tracker, allowing each per-asset policy to focus on contact and actuation across diverse trajectories of that object. Fine-grained contact and phase-grounded progress rewards keep the fingers on the moving link and pace the passive joint along the reference. On real videos, Art2Sim improves execution success from 38.6% for the strongest physics-based HOI baseline to 68.1%, while also leading on generated videos and motion-captured references. Moreover, under the same physics refiner, our reconstructions consistently outperform those of the strongest reconstruction baseline. Preliminary experiments on policy distillation and humanoid-robot retargeting suggest potential for downstream embodied applications.
