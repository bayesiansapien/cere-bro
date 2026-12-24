---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.10888
url: https://huggingface.co/papers/2612.10888
arxiv_url: https://arxiv.org/abs/2612.10888
date: 2026-12-23
---

# ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies

While modern video editors reliably handle conventional spatial and appearance edits, even frontier closed-source systems struggle on harder tasks requiring temporal choreography, causal reasoning, or reference-guided structural transfer. End-to-end editors entangle spatio-temporal planning with pixel synthesis, making it difficult to coordinate multi-step motion, physical interactions, and 3D structural changes directly in pixel space. We present ProxyEditor, which decouples planning from rendering via executable 3D visual proxies: a multimodal coding agent plans timing, motion trajectories, physical contacts, and target geometry in explicit 3D code, rendering a proxy video that conditions a pretrained video generator for photorealistic, source-consistent synthesis. Because video editing is grounded in a source video, full 3D scene reconstruction is redundant and cost-prohibitive, and we instead model only the edit-local structural delta. We therefore design a structured Edit-Local Proxy Compiler via a plan-compile-verify-patch pipeline that cuts proxy cost by over 20x relative to full-scene reconstruction, paired with a video generator adapted for structural rendering. Trained solely on temporal corpus ProxyTemp-5K, ProxyEditor improves open-weight INT8 MiniMax-H3 on OmniEdit-Bench by 27.2% overall, 93.2% on Temporal, and zero-shot by 45.8% on Reasoning and 25.1% on Reference, surpassing commercial editors including MiniMax-H3 (Proprietary), Wan 3.0, and Seedance 2.5. It further generalizes zero-shot, achieving state-of-the-art performance on the physical benchmark PhyCoVE and competitive results against leading closed-source models on CoVEBench. Rather than scaling paired editing data for every task, our results point to a modular paradigm where lightweight edit-local 3D programs handle open-world planning and a video generator learns source-grounded structural rendering once.
