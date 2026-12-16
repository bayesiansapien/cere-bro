---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.20721
url: https://huggingface.co/papers/2612.20721
arxiv_url: https://arxiv.org/abs/2612.20721
date: 2026-12-15
---

# BiSeek: Repurposing Generative Video--Language Models for Fine-Grained Perception

Fine-grained video perception requires language understanding to be associated with specific times and regions. Generative video--language models provide semantic context through autoregressive response states, while their native video positions retain temporal and spatial indices. Under a video-first input order, however, causal attention prevents these visual positions from incorporating the subsequent instruction. We introduce BiSeek, which brings language conditioning into native video states through the joint design of bidirectional contextualization and structure-preserving readouts. The encoder allows video and query positions to integrate the complete input before prediction. The readouts use unit boundaries for temporal extent, time-addressed spatial patches for box geometry, and query--boundary conditions for mask-set prediction with independently encoded image features. All output times reuse one backbone encoding of the video--query pair, without an intermediate generated response. BiSeek achieves strong results on Charades-TimeLens and leads the listed comparisons on ReVOS and GroundMoRe.
