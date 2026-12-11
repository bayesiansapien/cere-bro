---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.11580
url: https://huggingface.co/papers/2612.11580
arxiv_url: https://arxiv.org/abs/2612.11580
date: 2026-12-10
---

# Inference-Time Self-Aligned Drift for Few-Step Flow Matching

Flow Matching (FM) provides an efficient formulation for continuous-time generative modeling through deterministic transport. However, coarse ordinary differential equation (ODE) inference can suppress variation in the generated distribution when sampling is reduced to only a few steps. Stochastic differential equation (SDE) sampling offers a source of random fluctuations, but simply adding isotropic noise to a coarse update cannot generally restore the lost covariance. To improve few-step generation, we propose Self-Aligned Drift (SADrift), an inference-time framework that combines a velocity-history drift correction with local stochastic refinement. Specifically, SADrift forms the drift from the difference between the current velocity and a moving average of past predictions. It then integrates this drift with Gaussian fluctuations through an exact local Ornstein--Uhlenbeck transition, calibrating the noise scale from the model's response to previous sampling perturbations. For linear FM, we quantify the covariance omitted by a population Euler step and relate it to velocity changes along the flow. By accounting for stochastic history and calibration bias, we derive conditions for reducing the leading local covariance error. The refinement requires no retraining, external guidance models, or additional neural function evaluations (NFE). On ImageNet-256 with SiT-XL/2, SADrift cuts 10-NFE Euler FID from 8.35 to 3.82 and reaches 2.00 with 20-step Heun2 (vs.\ 2.06 at 250 steps). It also improves VBench temporal consistency scores on few-step video generation with a distilled Wan2.1 pipeline.
