---
source: farmer/huggingface
farmed: 2026-12-17T10:35:06.664687+05:30
arxiv_id: 2612.25078
url: https://huggingface.co/papers/2612.25078
arxiv_url: https://arxiv.org/abs/2612.25078
date: 2026-12-16
---

# Estimating LLM Serving Latency Near and Beyond the Training Data

Choosing hardware for serving a large language model (LLM) requires latency estimates for GPUs and models that have not been measured. In this work, we investigate how the error of such estimates changes when the GPU, the model, or the deployment's configuration differs from the training data, and how much one measured run on the target GPU improves them. We predict time per output token (TPOT) with a roofline bound computed from public specifications and with learned corrections to it. We hold out GPUs, GPU families, models, and attention designs from 3,286 runs of the public InferenceX benchmark. We then test the methods blind on five batches of our own measurements on eleven GPUs, released as ServeRoofline-Bench. Near the training data, the learned methods have median TPOT errors of 11.7 to 12.4%, against 68.5% for the bound. On our runs, corrections trained on InferenceX alone overestimate latency on about nine runs in ten. Most InferenceX runs serve large models on four or eight GPUs and stay far below the bound, while most of ours use one or two GPUs and come close to it. Adding 530 of our runs to the InferenceX training data reduces the correction's median error from 63.0% to 11.5% on three GPUs absent from all training data, with models that are in our training runs. Scored on held-out InferenceX runs, the same addition significantly lowers the error at three of the six hold-out levels and raises it by 2.7 points at one. With one short run on the target GPU, rescaling the bound gives a median error below 7% in every blind test on NVIDIA GPUs, and 21.7 to 23.3% on AMD MI350X. On our NVIDIA runs, a correction trained on similar runs has a lower median error than the bound alone in every blind test where it was scored. We also release ServeRoofline, a tool that estimates TPOT before a deployment is measured, with or without one run on the target GPU.
