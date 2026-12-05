---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05986
url: https://huggingface.co/papers/2612.05986
arxiv_url: https://arxiv.org/abs/2612.05986
date: 2026-12-04
---

# ABot-World-0.5: Reliable Physical Intelligence via Scaling

The next frontier for interactive world models is not visual realism, but worlds whose physical consequences can be relied upon - governed by an unbroken Chain of Causation (CoC) in which every action alters scene state and shapes what follows. We present ABot-World-0.5, pairing Iris-5B for action-conditioned video with Halo-30B for native audiovisual generation, to establish how physical intelligence scales with interaction data and model capacity. Scaling from 150K to 1.2M samples more than doubles physical reliability for both models, lifting previously near-failing dynamics such as gravity into consistent behavior. At 1.2M, data alone brings both models together on local contact, whereas multi-agent reactions and long-term memory plateau at 5B and are unlocked by Halo-30B, which also surpasses Iris-5B's 1.2M score with 37.5% less data. Sustaining this scaling requires a closed-loop stack across data, training, and live interaction: PhysTracer curates temporally annotated causal events, EventAlign binds local prompts to audiovisual latents across shared context, and physics-guided recursive self-improvement turns rollout failures into targeted training data. At inference, few-step causal distillation and FantasyDecoder stream Halo at 720p and 24 FPS with synchronized audio, while FantasyEvo refines offline prompt harnesses for single-pass live steering. Together, these advances chart a full-stack path toward Reliable Physical Intelligence in worlds where users can anticipate the effects of every action.
