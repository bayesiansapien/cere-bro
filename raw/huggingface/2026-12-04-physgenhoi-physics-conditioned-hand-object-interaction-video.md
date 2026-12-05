---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.02329
url: https://huggingface.co/papers/2612.02329
arxiv_url: https://arxiv.org/abs/2612.02329
date: 2026-12-04
---

# PhysGenHOI: Physics-Conditioned Hand-Object Interaction Video Generation

Video generation models synthesize visually plausible hand--object interactions, yet visual plausibility does not imply physical validity. How an object is manipulated by a hand depends on both the object's physical properties and the way the hand interacts with it. The same hand action can produce different object responses under different physical conditions. The challenge is therefore to generate hand actions and object responses that are consistent with each other and with the specified physical conditions. We propose PhysGenHOI, a framework that generates hand--object interaction videos aligned with the physical condition. Specifically, we introduce explicit physical reasoning to generate a physics program and verify it in simulation. In addition, we retrieve a hand motion according to the interaction type and fit it to the object, ensuring the coordination between the hand action and the simulated response. The simulated object response and fitted hand motion together form PhysState, which conditions a pretrained video model. Moreover, we apply a dedicated physics-reward optimization to encourage the generated hand and object motions to follow PhysState while maintaining background consistency. Experiments on 300 configurations spanning physical quantities of mass, mass distribution, friction, restitution, torque, and fragility show improved physical consistency and visual realism over state-of-the-art baselines. PhysGenHOI also generates frame-aligned human--robot video pairs in a pick-and-place case, demonstrating potential use in scalable robot learning. Project page: https://binzhuxie.github.io/PhysGenHOI/.
