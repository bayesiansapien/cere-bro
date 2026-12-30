---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.43893
url: https://huggingface.co/papers/2612.43893
arxiv_url: https://arxiv.org/abs/2612.43893
date: 2026-12-30
---

# HyperCLOVA X OMNI: Orchestrating Helpful and Reliable Agents for Real-World Services

We present HyperCLOVA X OMNI, a multimodal model built to work as an agent on real-world services. It takes text, images, video, and audio, replies with text and tool calls, and is built to be useful, affordable, and controllable. On K-OnlineWebArena, our internal web agent benchmark of 692 tasks on 24 live Korean sites, it completes 88.3% in a vision-based mode, within 3.9 points of the best commercial API model we compare. Its efficient mixture-of-experts architecture and vision-based input keep one task at 0.46 US cents at the GPU rental price, the lowest of six measured models. Among open models of a similar class, it scores highest on 10 of 12 Korean and 6 of 10 tool-use benchmarks. We believe an agent on services that people share must keep to the line its operator sets. Our companion benchmark shows that a policy in the prompt is not enough for any of ten models, so we build this control into the running system and its harness: with the facts of a request stated first, HyperCLOVA X OMNI follows the policy in 47.2% of episodes, up from 34.4%. Our harness lets it head a team of workers for industry needs, from long-video summarization to multi-drone search. A compact edge model, HyperCLOVA X OMNI Edge, has the best average among small open models on spatial and embodied perception, and its variant HyperCLOVA X OMNI Edge Decisions returns a decision without writing text, several times faster. We report what scores do not show: (1) using in-context examples has to be trained; (2) long inputs are better searched than read; (3) once a model can ground, grounding scores stop predicting task completion. Our training optimizations are contributed to open-source projects, and twelve of the benchmarks are ours. HyperCLOVA X OMNI will be available in NAVER services and across the businesses of NAVER CLOUD. We hope these lessons help the field build agents that real services can rely on.
