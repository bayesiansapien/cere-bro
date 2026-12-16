---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18693
url: https://huggingface.co/papers/2612.18693
arxiv_url: https://arxiv.org/abs/2612.18693
date: 2026-12-15
---

# LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence

Wearable assistants and embodied robots must answer spatial questions from continuous video streams, including questions about objects and places no longer in view. Processing the entire observation history for each query is impractical, while uniform frame sampling may miss relevant observations. Moreover, retrieving visual evidence alone may not provide the persistent spatial information needed to reason across time and changing viewpoints. We present LiveSpace, a training-free framework that combines online spatial memory construction with query-aware reasoning. As video arrives, LiveSpace uses monocular geometry and object detection to incrementally build a spatial memory of persistent 3D object instances, their spatial histories, and camera trajectories, alongside a temporal index of scene observations. At query time, a plan-retrieve-answer procedure identifies the evidence required by each question, retrieves relevant temporal windows and spatial memory readouts, and assembles them into a compact context for a frozen MLLM under a bounded answering-input budget. Experiments on UCS-Bench and OVO-S-Bench show that LiveSpace improves accuracy over uniform frame sampling with the same frozen MLLM, while supporting online memory construction at the incoming stream rate and low-latency responses. Further analyses show that temporal evidence retrieval and persistent spatial memory provide complementary benefits for spatial reasoning.
