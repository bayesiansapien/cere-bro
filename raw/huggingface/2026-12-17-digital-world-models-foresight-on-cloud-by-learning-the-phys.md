---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.161202+05:30
arxiv_id: 2612.26213
url: https://huggingface.co/papers/2612.26213
arxiv_url: https://arxiv.org/abs/2612.26213
date: 2026-12-17
---

# Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure

We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, making maintenance challenging. Existing solutions rely on observability and are reactive. They detect incidents only after they happen. World models let physical AI predict consequences of actions, in the real world (e.g., robotics and self-driving cars). In the cloud, we model system load, API calls and telemetry as a dynamical system. We present two DWMs: (1) cloud-1, a latent predictive model, designed to learn how an environment responds to users and agents, predicts events ahead of time to prevent incidents and maintain systems in a healthy state. (2) cloud-g, a diffusion model that generates realistic cloud scenarios and serves as a simulator. We evaluate them, in a first study, on scenario workloads run on real infrastructure, always on environments or sessions unseen in training. Both DWMs, with 1.3M and 8.0M parameters respectively, outperform 29 forecasting models run in more than 50 configurations, including state-of-the-art time-series foundation models (up to 2.5B parameters) given covariates and fine-tuned when possible. The specificity of infrastructure data makes this problem uncharted. DWMs are paving the way with next-gen intelligence to provide foresight to clouds.
