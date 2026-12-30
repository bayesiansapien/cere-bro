---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.27098
url: https://huggingface.co/papers/2612.27098
arxiv_url: https://arxiv.org/abs/2612.27098
date: 2026-12-28
---

# Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech

Bridging modalities matters. It determines how a large language model (LLM) perceives, reasons over, and acts upon continuous sensory streams without sacrificing post-trained intelligence. Yet prevailing designs either force the LLM to swallow raw tokens via brute-force alignment that degrades reasoning, or chain frozen models through discrete text harnesses that strip paralinguistic cues, sever gradients, and enforce turn-by-turn waiting. Observing that frozen linear layers backpropagate exact input-activation gradients while concurrent listening and speaking share one linguistic-acoustic prior across separate causal histories, we introduce Skydive Duo, a differentiable latent bridging framework. Skydive Duo couples a frozen LLM with a lightweight speech tower via layer-wise low-rank additive projections, and reuses that single frozen LLM and shared speech tower across four state-isolated lockstep streams trained on natural two-track dialogues with non-destructive silence gating. Across frozen 27B and 313B Mixture-of-Experts (MoE) backbones, it updates under 1% of parameters with zero text-path drift for 4.30x real-time unified speech understanding and synthesis, while full-duplex weight symmetry cuts trainable parameters by 44.7% and delivers 160 ms first-audible responses. Even with listening-stream text emission shut off, where text relays fail, latent bridging answers unseen spoken queries, composes frozen speech experts to surpass the 130B monolith Chimera-130B, and couples frozen Wan2.1 video diffusion with a 100% frozen pi0.5 policy (15.0% lower LIBERO error), showing that foundation models need not swallow every modality when differentiable latent bridging can grow specialist organs around drift-free anchors.
