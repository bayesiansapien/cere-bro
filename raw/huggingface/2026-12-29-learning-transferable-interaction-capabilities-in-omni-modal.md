---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.31986
url: https://huggingface.co/papers/2612.31986
arxiv_url: https://arxiv.org/abs/2612.31986
date: 2026-12-29
---

# Learning Transferable Interaction Capabilities in Omni-modal LLMs

Omni-modal large language models (Omni-LLMs) integrate vision, audio, and text for a joint understanding of multimodal content. However, multimodal understanding capabilities do not necessarily transfer to multimodal interaction, where users communicate with models through speech and multimodal inputs arrive as temporally interleaved streams across multiple turns. To enable this interaction capability, we introduce OmniStream, a framework that combines a new data pipeline and a post-training strategy to adapt Omni-LLMs to this interaction setting. First, we develop a data synthesis pipeline to construct OmniStream-Instruct (94.6K turns across 63.4K conversations), where users directly query models through natural speech embedded in scene audio and engage in multi-turn conversations with follow-up requests. We also introduce OmniStream-Bench to evaluate both single-turn spoken-query understanding and multi-turn conversational interaction. To adapt Omni-LLMs to this spoken interaction interface while retaining their existing multimodal capabilities, we introduce Verified Sampling Fine-Tuning (VSFT), which samples correct training targets from a distribution close to that of the pretrained model. To evaluate generalization, we adapt three families of Omni-LLM backbones. Our experiments show that, compared with the base models, OmniStream improves both single-turn spoken-query understanding and multi-turn interaction on our in-domain benchmark, while also achieving gains on external benchmarks with different modality configurations, including single-turn spoken audio-visual QA, streaming audio-visual interaction, video-text conversation, and audio-only conversation. Specifically, on Qwen3-Omni, multi-turn accuracy increases from 20.1% to 42.6%, with additional gains of 10.7, 7.5, and 2.5 percentage points on QIVD, EgoConv, and OmniMMI, respectively.
