---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.35525
url: https://huggingface.co/papers/2612.35525
arxiv_url: https://arxiv.org/abs/2612.35525
date: 2026-12-28
---

# TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models

Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon rollouts. We trace this temporal drift to causal context propagation: key/value (K/V) projections commit each video chunk into the KV cache once, which is then repeatedly queried by subsequent chunks across multiple denoising steps while continuous latent rollouts progressively compound errors forward. Relying on local, chunk-independent reconstruction objectives, standard quantizers and uniform low-rank compensation overlook this cross-chunk propagation structure, reconstructing all channels equally. To address this, we propose TRACER (Temporal Response-Aware Calibration for Error Reduction), a post-quantization K/V calibration method guided by causal attention sensitivity. Specifically, TRACER quantifies how strongly future chunks' attention outputs respond to perturbations in each cached channel, leveraging this sensitivity to allocate a finite low-rank budget toward the most impactful error directions. Guided by causal attention sensitivity, the low-rank correction branch is calibrated in closed form against full-precision targets on self-generated quantized trajectories via two-pass recollection. Experiments across four world models and four quantizers show that TRACER consistently improves visual quality and visual plausibility. Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16.
