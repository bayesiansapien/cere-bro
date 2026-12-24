---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.15424
url: https://huggingface.co/papers/2612.15424
arxiv_url: https://arxiv.org/abs/2612.15424
date: 2026-12-23
---

# OmniSyntax: Code as a Unified Multimodal Representation for Agents

Multimodal models typically require a dedicated encoder and alignment training for each new modality. We introduce OmniSyntax, a training-free framework that represents images, video, audio, 3D scans, and robot scenes as executable programs. A coding agent, the reconstructor, writes and revises each program to reconstruct its input, and we verify the reconstruction by running the program without access to the source. A reasoning agent, the solver, can then read programs from multiple modalities together to answer questions or control a robot. To evaluate how well agents can write and interpret code representing multimodal contexts, we propose OmniRead, which tests reconstructors and solvers across five multimodal tasks. We found that OmniSyntax enables perception without a modality encoder, allowing models to reason over modalities they were never trained on: GPT-6-Astra, which cannot accept audio input, achieves 62% accuracy on a video-audio question answering subtask, comparable to the performance of the native multimodal model Gemini 4 Argon at 64%. OmniSyntax also enhances cross-modal fusion: for GPT-6-Astra, it outperforms the original context by 3.0, 4.0 and 16.7 points on image-table, image-3D and image-robot-state fusion, respectively. Together, these results establish executable code as a unified, universal, inspectable medium for multimodal perception and fusion.
