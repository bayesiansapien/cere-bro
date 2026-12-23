---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.19105
url: https://huggingface.co/papers/2612.19105
arxiv_url: https://arxiv.org/abs/2612.19105
date: 2026-12-22
---

# Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models

Omni models possess diverse perceptual capabilities, yet whether they can jointly use the evidence required by a question and distinguish it from cross-modal distractions remains insufficiently understood. To assess this ability, we introduce OEABench, a fine-grained evidence attribution benchmark comprising 5,154 questions across ten directed tasks involving visual content, speech semantics, non-speech sounds, and paralinguistic attributes. Guided by Minimal Sufficient Evidence Sets, we use controlled audiovisual composition to construct questions requiring associations between cue and answer evidence from different modalities, enabling targeted assessment of joint understanding across evidence combinations. Option provenance annotations distinguish segment-association errors, intra-modal hallucinations, and cross-modal hallucinations, extending error analysis beyond answer correctness to the content models confuse. We evaluate 17 open-weight and proprietary omni models and conduct evidence deletion and counterfactual text interventions to examine responses to missing evidence and misleading information. OEABench provides a systematic framework for assessing joint understanding and evidence attribution, revealing specific capability gaps obscured by aggregate audiovisual performance.
