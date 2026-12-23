---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.19876
url: https://huggingface.co/papers/2612.19876
arxiv_url: https://arxiv.org/abs/2612.19876
date: 2026-12-22
---

# Sys0.5: Decoupling Action Generation from Physical Execution for Dexterous Manipulation

Remote robot APIs can bring general-purpose foundation models to robots with modest onboard compute, but their responses are long and variable, with a median response time of 845 ms in one measured configuration. This timing mismatch is especially consequential in contact-rich dexterous manipulation, where fingertip support and friction can shift within tens of milliseconds, potentially causing an object to slip before the next action chunk arrives. We hypothesize that learning physical execution separately from action generation can improve control, reduce reliance on frequent upstream inference, and preserve the benefits of stronger guidance. To bridge this execution gap between black-box action generation (System 1) and low-level motor control (System 0), we introduce Sys0.5, a 319k-parameter, model-external sensorimotor executor that treats action chunks as motion guidance and adapts their execution through live proprioceptive feedback. In simulated 16-DoF LEAP Hand reorientation with a state-based PPO surrogate, Sys0.5 improves primary success by 17.6 percentage points over two baselines at 250 ms latency under a matched fixed-stride schedule issuing 45% fewer upstream requests than arrival-triggered querying. With the executor frozen, success at 1000 ms increases from 2.6% to 36.3% across four progressively stronger upstream policy checkpoints. Further experiments reveal zero-shot transfer to unseen object conditions and actuator changes, while broader multi-object training can increase survival yet reduce task success. Together, these findings motivate a path toward independently scalable yet cooperative task and sensorimotor intelligence, where physical interaction remains continuous and benefits from increasingly capable upstream models.
