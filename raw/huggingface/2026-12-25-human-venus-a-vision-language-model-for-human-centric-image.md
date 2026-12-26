---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.32047
url: https://huggingface.co/papers/2612.32047
arxiv_url: https://arxiv.org/abs/2612.32047
date: 2026-12-25
---

# Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding

Human understanding ranges from reading subtle changes in expression and posture to interpreting behavior in complex social settings. Multimodal large language models can describe an event in considerable detail yet struggle to give a coherent account of each participant's actions. We address this gap with Identity-Aware Human Understanding, a framework that takes the individual as its unit of analysis and relates a person's enduring identity to their changing appearance and behavior. Its five interrelated dimensions capture a person's appearance and state at each moment, trace the course of their actions, and describe how they interact with other people and their surroundings. These observations help explain a person's intentions in context. Building on this framework, we develop Human-Venus, a human-centric multimodal large language model for fine-grained understanding of individuals in images and videos. We link annotations from diverse sources into person-specific evidence chains, yielding over 620,000 training examples at multiple levels of detail. During multitask supervised fine-tuning, shared low-rank adaptation and multimodally conditioned sparse expert routing enable joint learning across all five dimensions. To evaluate these capabilities, we introduce Individua, a multimodal benchmark with 5,000 questions across 18 subtasks. The questions and reference answers link each person's actions and role in an event to their intentions and circumstances. In comparisons with 14 open-source models and three leading closed-source models, GPT-5.6-Sol, Gemini-3.7-Flash, and Qwen3.8-Max, Human-Venus ranks first overall on Individua and on seven of eight public human-centric benchmarks. These results establish its leading performance across human-centric tasks. Human-Venus also outperforms its base model on all three general video benchmarks, demonstrating strong cross-task generalization.
