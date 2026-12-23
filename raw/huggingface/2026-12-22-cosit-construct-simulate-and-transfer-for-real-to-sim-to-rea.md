---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.34071
url: https://huggingface.co/papers/2612.34071
arxiv_url: https://arxiv.org/abs/2612.34071
date: 2026-12-22
---

# CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation

Real-world trial and error is costly, limiting opportunities for robots to acquire experience. We present CoSiT, a real-to-sim-to-real framework in which an agent policy evolves through varied simulated trials and uses the resulting trial record to act on the real robot. At the core of CoSiT is a simulation system that combines physical fidelity with photorealistic rendering. A vision-language agent writes code to construct a 3D scene from a visual observation of the real world. A physics engine simulates robot-object interactions, which we render as physical proxy videos using simplified geometry and materials. To make these proxy videos photorealistic, we curate 3,944 paired real and simulated episodes to train and evaluate an autoregressive video diffusion renderer. On the test set of 191 episodes, CoSiT outperforms all four baselines on all six metrics for autoregressive rollouts. In our ablation, including robot-object interactions in the physical proxy improves video prediction fidelity, reducing LPIPS by 10.4% relative to a proxy that shows only robot motion. To test whether experience gained in CoSiT improves real-robot execution, we deploy the same fixed policy on four tasks with and without its simulation trial record. Using the record reduced the total number of action segments by 62.0% and total active execution time by 39.7%.
