---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18627
url: https://huggingface.co/papers/2612.18627
arxiv_url: https://arxiv.org/abs/2612.18627
date: 2026-12-15
---

# Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces

Robot-use agents (RUAs) built on large proprietary vision-language models (VLMs) generalize beyond specialist visuomotor policies, yet remain too slow for real-time control due to remote APIs, verbose chain-of-thought (CoT) code, and growing visual histories. Compact open-weight VLMs run far faster but lag sharply on manipulation, while direct training over unconstrained coding obscures what drives generalist control. We study the action-and-feedback layer between a VLM and robot hardware, termed the Agent-Robot Interface (ARI), and uncover a bias-variance trade-off. Missing primitives or closed-loop feedback cause approximation bias, whereas redundant APIs and unconstrained coding inflate finite-data learning variance. Balancing both reveals an inverted-U effect of ARIs favoring a Minimal-Complete ARI (Min ARI) regime near expressivity saturation. Within this regime, manipulation reduces to core primitives governed by semantic-spatial grounding, 3D relative motion, and closed-loop self-correction, enabling zero-shot transfer to unseen benchmarks and physical robots. Guided by these findings, we introduce Lento 1.0, an open-weight RUA built on Qwen3.8-27B at a concrete Min ARI via pure-simulation closed-loop SFT on 6.6k trajectories without RL or real-robot data. Lento internalizes all three capabilities without explicit CoT over compact structured inputs and outputs. At runtime, RUAInfer combines cloud and cloud-edge acceleration to cut turn-to-turn latency. Across eight simulation benchmarks spanning four seen and six unseen splits, six general multimodal benchmarks, and three physical robots covering cluttered manipulation, disturbance recovery, and unseen tasks such as Sudoku, Lento outperforms open-weight RUAs and approaches GPT-6 Astra while preserving general knowledge, achieving 0.89s network-excluded real-world end-to-end latency, over 10x faster than GPT-6 Astra.
