---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.28983
url: https://huggingface.co/papers/2612.28983
arxiv_url: https://arxiv.org/abs/2612.28983
date: 2026-12-18
---

# Pelican-Sim 2.0: A Unified World Model Simulator for Open-World Embodied Interaction

Scaling embodied intelligence requires extensive interaction with the physical world, yet collecting robot experiences and repeatedly executing candidate behaviors in real environments remain costly. Generative world models offer a complementary route to scalable interaction, but extending them from localized manipulation to open-world settings requires composable control, learning from heterogeneous supervision, and persistent scene context. We introduce Pelican-Sim 2.0, a unified world model simulator that predicts the visual consequences of specified actions or instructions across navigation, autonomous driving, robotic manipulation, and mobile manipulation. We represent global movement and local manipulation as composable visual action videos and model their coupled consequences with a three-stream diffusion transformer. A three-stage training strategy progressively adapts visual dynamics to general and embodied videos, learns factorized controls through cross-domain multi-task supervision, and models their coupled effects using jointly annotated mobile-manipulation trajectories. Our Agentic Keyframe Memory (AKM) module retrieves earlier views of relevant scenes and objects to guide generation beyond the recent observation window. Benefiting from these designs, Pelican-Sim 2.0 ranks first among the compared models on WorldOracle (SV Score on Core, Policy, and Long), WorldSimProbe (RMFA on RoboTwin T2 and T3), and HTEWorld (EWMScore), and leads the official TriWorldBench rankings for tri-view consistency (87.68) and task alignment (87.65). Its SV Score exceeds that of the best listed baseline by 5.53 to 10.53 points across the five WorldOracle settings. Its EWMScore of 64.50 surpasses WEM (Wan2.2) by 3.02 points. We will release our training code and model weights.
