---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.32299
url: https://huggingface.co/papers/2612.32299
arxiv_url: https://arxiv.org/abs/2612.32299
date: 2026-12-22
---

# Rosace: Serving Many Few-Step Diffusion Models for Image Generation and Editing

Model-as-a-service platforms serve a growing catalog of image generation and editing models, many of which are now distilled from 50-100 denoising steps down to 4-8. Serving such catalogs on shared GPUs requires adapting GPU allocation to bursty demand across models and uneven costs across each model's VLM encode, DiT denoise, and VAE decode stages. But a model can run only on GPUs that hold its weights, and GPU memory cannot hold enough replicas of every model to cover its bursts. Existing systems therefore either bind models to fixed GPUs, limiting where a burst can be served, or load weights from host memory on demand, which fits the service-level objective (SLO) slack of 50-step models but exceeds the sub-second slack of few-step ones.
  We present Rosace, a system for serving many few-step diffusion models on a multi-GPU node under one principle: store once, run anywhere. To this end, its data plane keeps the entire catalog resident across the node's GPUs by sharing the VLM across models and partitioning the shared VLM and each DiT into one slice per GPU. Using the node's fast GPU interconnect, any GPU can rebuild any DiT from peer slices within one denoising step. Its execution plane decouples the three stages from fixed GPUs: each stage and each denoising step runs on any number of GPUs, using streamed VLM encoding, sequence-parallel DiT denoising, and strip-wise VAE decoding. At stage and step boundaries, its control plane assigns each request the fewest GPUs to meet its deadline, lends idle GPUs under light load, and sheds infeasible requests under overload. On an NVLink-connected 8xH100 node serving ten models, Rosace improves SLO attainment by up to 56.2 points over DiFlow, the strongest baseline, and sustains up to 5.7x its load at 80% SLO attainment.
