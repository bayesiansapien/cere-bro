---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.22854
url: https://huggingface.co/papers/2612.22854
arxiv_url: https://arxiv.org/abs/2612.22854
date: 2026-12-18
---

# Can Text-LLMs Directly Read and Write Audio? A Cross-Domain Auditory Check-up for Frontier Models

Frontier large language models (LLMs) possess rich acoustic knowledge, yet can they truly read and write sound? We introduce AudioGram, a benchmark with 618 cases across 12 tasks in speech, general audio, and music. Through a unified text-only interface, LLMs read spectrograms and write executable programs to synthesize sound without additional training or specialized audio models at inference time. Our automated evaluation uses human-verified annotations for understanding and combines specialist audio evaluators with rubric-based judging to separately assess perceptual quality and instruction adherence. Among 23 frontier LLMs, GPT~6.3 Astra leads in both generation and understanding. We observe domain-dependent asymmetries in reading and writing sound. The vast majority of models perform better at speech synthesis than at speech transcription, while the opposite trend emerges in music. These asymmetries reveal a broader capability gap: LLMs exhibit promising acoustic modeling abilities yet struggle to recover semantic content. Further experiments reveal that specialized renderers improve acoustic quality but can compromise content fidelity. Surprisingly, higher-resolution spectrogram images underperform numerical spectrograms, while native audio improves speech perception at the expense of fine-grained acoustic sensitivity. Our findings highlight the need for more general and balanced auditory intelligence in LLMs.
