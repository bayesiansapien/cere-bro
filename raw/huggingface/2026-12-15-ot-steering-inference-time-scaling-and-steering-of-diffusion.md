---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.16641
url: https://huggingface.co/papers/2612.16641
arxiv_url: https://arxiv.org/abs/2612.16641
date: 2026-12-15
---

# OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport

Particle-based inference-time steering improves diffusion generation by reallocating computation according to intermediate rewards, but typically overlooks inter-particle geometry. Reward-driven replacement can therefore discard promising particles whose potential is not yet reflected in their scores. Our insight is to formulate steering as transport from the current particle distribution to a reward-tilted target distribution. Accordingly, we propose OT-steering, which uses optimal transport to approach the reward-tilted distribution while controlling geometric cost. The resulting transport plan provides particle-specific conditional distributions for two steering mechanisms. Discrete Transport Steering (DTS) realizes transport through resampling or greedy selection based on these conditional distributions, jointly accounting for rewards and geometry. Its constrained variant incorporates capacity and coverage constraints, offering a flexible design space for diversity and stability. To extend the framework to flow matching models with deterministic sampling, Barycentric Transport Steering (BTS) constructs barycenters as conditional expectations under the transport plan, enabling directed exploration while retaining the highest-reward particle. Experiments on SDXL, SD3.5, FLUX.1, and FLUX.2 demonstrate further improvements in generation quality, highlighting the value of particle geometry for inference-time scaling.
