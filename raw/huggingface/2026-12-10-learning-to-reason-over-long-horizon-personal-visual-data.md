---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.15482
url: https://huggingface.co/papers/2612.15482
arxiv_url: https://arxiv.org/abs/2612.15482
date: 2026-12-10
---

# Learning to Reason over Long-Horizon Personal Visual Data

Personal AI agents are gaining popularity, aiming to understand users' context and then act on their behalf, primarily through text-based interactions with users. Yet much of users' data and insights is multimodal, accumulated over years across their smart devices (e.g., photos, screenshots, videos, and slides). As a result, many user requests may involve reasoning over long-horizon multimodal personal data. In this paper, we study the setting where agents need to answer questions grounded in long personal photo histories. We first build a benchmark of 167,286 images from 213 people and 17,040 independently validated question--answer pairs guided by user-elicited needs. This benchmark reveals that long-horizon visual understanding is costly, and that the key to an effective personal AI agent is knowing how to find relevant evidence and decide when to escalate from textual memory to visual inspection. Motivated by these insights, we present camroll-agent, a trainable agent for question answering over personal photo histories. Our camroll-agent searches a hierarchy of summaries, image captions, and source images. To learn this evidence-acquisition policy, we introduce a modality-aware GRPO objective that relates textual and visual evidence use to answer quality while reweighting question groups. Our trained agent, using Qwen3.8-27B, performs on par with proprietary models, including Gemini 3.7 Flash, Claude Opus 5, and GPT 5.6 Sol.
