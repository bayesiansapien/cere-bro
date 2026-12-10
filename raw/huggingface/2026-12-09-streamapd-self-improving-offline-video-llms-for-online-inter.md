---
source: farmer/huggingface
farmed: 2026-12-10T10:48:47.507447+05:30
arxiv_id: 2612.11333
url: https://huggingface.co/papers/2612.11333
arxiv_url: https://arxiv.org/abs/2612.11333
date: 2026-12-09
---

# StreamAPD: Self-Improving Offline Video LLMs for Online Interaction via Agentic Policy Distillation

Video understanding has become a standard capability for mainstream Multimodal Large Language Models (MLLMs), improving rapidly with their iterative advancements. However, their performance in streaming video interaction has noticeably stagnated. We attribute this discrepancy to two major gaps. First, the temporal scope required by a streaming query frequently misaligns with the global context assumed in offline settings; we define this as Intent Mismatch. Second, offline-trained models inherently lack the ability to remain silent when appropriate; we define this as Proactive Mismatch. To bridge both gaps, we first introduce StreamAgent, a training-free agentic framework that guides offline MLLMs to focus on current frames before retrieving earlier evidence on demand, and to actively control when to respond. While StreamAgent brings broad gains without training, its multi-step pipeline requires extra computation and remains susceptible to errors in intermediate frame selection and response filtering. To address this, we propose StreamAPD, a single-stage, self-supervised agentic policy distillation paradigm. By using StreamAgent built on the same base model as a teacher, StreamAPD internalizes this multi-step behavior directly into the model weights for end-to-end inference. Experiments across nine streaming benchmarks and three MLLM backbones show that StreamAPD matches or surpasses StreamAgent and existing online MLLMs while preserving the models' offline video understanding capabilities, achieving broad and substantial gains across streaming perception, memory, and proactive interaction (e.g., up to +13.13 points in Overall score and +28.40 points on StreamingBench Proactive).
