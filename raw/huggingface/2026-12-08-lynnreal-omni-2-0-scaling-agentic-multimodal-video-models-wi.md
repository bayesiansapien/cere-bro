---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.11071
url: https://huggingface.co/papers/2612.11071
arxiv_url: https://arxiv.org/abs/2612.11071
date: 2026-12-08
---

# LynnReal-Omni 2.0: Scaling Agentic Multimodal Video Models with a Director LLM for 1080p Film Production and World Interaction

Long-form audiovisual video production requires both narrative planning and fine-grained visual-acoustic synthesis, which neither standalone language models nor diffusion transformers achieve alone. We introduce LynnReal-Omni 2.0, an agentic multimodal video framework for native 1080p film production and world interaction. For planning, Omni-Agent adapts a community post-trained Qwen3.8-27B checkpoint via SFT and RLOO into our 27B Omni-Director, handling visual grounding, storyboarding, white-box 3D authoring, and closed-loop diffusion tool calling. For rendering, our 32B 50-block Omni-Base and 27B 42-block Omni-Flash share one end-to-end multimodal diffusion pipeline across text, image/video/audio references, body and hand pose, white-box 3D proxies, editing, native first-pass restoration, and bidirectional streaming with simulated history-error replay. Paired Reference-DINO bounding-box supervision, inverse-CFG training, and a T2V anchor mixture stabilize scaling and suppress pose and proxy leakage. To reach native HD without multi-step overhead, Omni-Refiner upgrades 756p drafts to 1080p in one forward pass while repairing white-box, pose, hand, and structural defects. A unified TDM and motion-region DMD distillation recipe accelerates both models, with Omni-Flash reaching 0.479 s latency on one H100 using a 3-step LoRA and Light-VAE, while aligning Omni-Director as the DiT's shared text encoder enables single-laptop deployment. Trained on ~190 TB of curated multimodal data and native-1080p repair pairs, Omni-Base ranks first on 432 WorldDraft conditions (66.81 overall, 82.64 realization, 78.44 persistence, 18.77 leakage), improves editing, reference generation, restoration, and visual reasoning, and directs a 12-shot, 120-second film. With bidirectional streaming and a 2B stereoscopic diffusion model, the system also supports interactive binocular 3D viewing on XR/VR displays.
