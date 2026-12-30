---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.44265
url: https://huggingface.co/papers/2612.44265
arxiv_url: https://arxiv.org/abs/2612.44265
date: 2026-12-29
---

# Gamma-Zero (γ_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation

Humanoid whole-body loco-manipulation requires continuous coordination between how a robot moves through its environment and how it interacts with objects. Learning such coordination across diverse tasks and environments remains challenging, particularly given the cost of collecting large-scale whole-body demonstrations. In this report, we present γ_0, a coarse-to-fine world-action model for humanoid whole-body loco-manipulation. Our approach builds on the observation that the same hand-object interaction can be realized through different whole-body motions. This flexibility allows us to learn interaction priors from large-scale egocentric human demonstrations and use them to guide whole-body motion generation. γ_0 operates at three levels of abstraction. System 2 jointly predicts future egocentric video and interaction trajectories to indicate the high-level intent. Then System 1 generates the coordinated whole-body motion for humanoid robots that realize the anticipated interactions. The resulting motions are translated to low-level motor commands by System 0 via a high-frequency whole-body humanoid controller. Within a single denoising process, interaction-mediated asymmetric attention gives System 1 access to visual context only through the evolving interaction states of System 2. We train γ_0 on over 11,000 hours of egocentric manipulation demonstrations with varying levels of motion annotation. Extensive evaluations on LocoManiLab and HumanoidArena demonstrate the competitive performance of γ_0 across diverse humanoid loco-manipulation tasks, particularly those requiring sustained coordination between locomotion and object manipulation. In real-world experiments on the physical robot, γ_0 outperforms all evaluated baselines, demonstrating its ability to coordinate whole-body movements across successive interactions in everyday environments.
