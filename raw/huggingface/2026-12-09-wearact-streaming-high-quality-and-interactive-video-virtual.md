---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.13700
url: https://huggingface.co/papers/2612.13700
arxiv_url: https://arxiv.org/abs/2612.13700
date: 2026-12-09
---

# WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On

Beyond low latency and high-fidelity garment rendering, a streaming virtual try-on framework also requires modeling user-garment interaction (e.g., jacket opening, hood lifting) to better reflect how people try on clothes in practice. In this work, we present WearAct, a streaming, high-quality, and interactive try-on framework. First, we develop an efficient pipeline that constructs training triplets consisting of a source video, a garment image, and a target video with interaction-rich content. Second, we design a multi-task training paradigm that benefits video virtual try-on with other related tasks (image try-on, general video editing, etc.). Third, to optimize interaction responses, we propose event-guided streaming reinforcement learning that explores forked rollouts near interaction events, and calculates rewards not only based on the current chunk but also considers future trajectories. We also introduce WearAct-Bench, a benchmark that measures garment fidelity, long-term consistency, and interaction correctness. Experimental results show that WearAct achieves state-of-the-art performance on both public and our proposed benchmarks. Project Page: https://taobaotmall-algorithmproducts.github.io/wearact/
