---
source: farmer/huggingface
farmed: 2026-12-02T12:00:31.657431+00:00
arxiv_id: 2611.37223
url: https://huggingface.co/papers/2611.37223
arxiv_url: https://arxiv.org/abs/2611.37223
date: 2026-12-01
---

# PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation

In multimodal reasoning distillation, post-training methods such as supervised fine-tuning (SFT) enable a student vision-language model (VLM) to learn stronger reasoning capabilities from a teacher model. However, on complex figures, teacher trajectories decouple visual deduction from text termination: the teacher resolves key visual cues early in the reasoning prefix, whereas fine-grained visual ambiguities trigger repetitive self-checking in the tail until hitting the token limit. Because standard SFT selects and supervises trajectories at the endpoint, filtering by final answers (as in rejection fine-tuning, RFT) discards valid teacher prefixes whenever rollouts fail to finish, while full-trace supervision forces the student to imitate repetitive tail loops. To address both limitations, we propose Prefix Rejection Fine-Tuning (PRFT), a simple and general prefix-supervised SFT framework built on two core designs. First, Prefix Reward probes cached teacher prefix states in a single step to rescue unfinished trajectories whose early deduction already points to the correct answer. Second, Prefix Credit Assignment supervises only the informative reasoning prefix, removes the repetitive tail, and appends a clean stop-and-answer transition. Across student scales, in-domain and out-of-domain scientific VQA splits, and zero-shot external chart and math benchmarks, PRFT improves student natural accuracy over standard RFT by +6.7% on Qwen3.5-4B (68.0% -> 74.7%) and +4.7% on Qwen3.5-9B (70.8% -> 75.5%) while cutting thinking tokens by roughly half (1.97x-2.25x), outperforming existing SFT variants and online reinforcement learning baselines.
