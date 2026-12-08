---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.046815+00:00
arxiv_id: 2612.07612
url: https://huggingface.co/papers/2612.07612
arxiv_url: https://arxiv.org/abs/2612.07612
date: 2026-12-07
---

# BLIP-Live-Jev: Learning Jev-Style Response Decision Controller for Proactive Streaming Video Assistance

Proactive streaming video assistants must repeatedly decide when to speak, while avoiding premature, repetitive, or incorrect statements. Continuous monitoring is essential, but useful responses are sparse. We present BLIP-Live-Jev, a framework that separates a dedicated Jev-style response controller from a response generation model. Formulating response decisions as an LLM-based classification task combines the strengths of pretrained VLMs with the inference efficiency gained by avoiding iterative generation. We first construct a training pipeline with supervised tuning followed by RL tuning, leveraging this inference efficiency to perform whole-episode rollouts on videos up to 300 seconds long. This trains response control over complete interactions without updating the answer model. We evaluate our resulting controller model on 14 tasks across three benchmarks, achieving a strong balance between inference cost and performance. Results show improved interaction quality on long egocentric videos including state-of-the-art performance on ESTP-Bench, up to 9x faster amortized inference when integrated with a Qwen3.5 model, and up to 96% lower token usage when integrated with Gemini and OpenAI APIs. Our code and models are released publicly.
