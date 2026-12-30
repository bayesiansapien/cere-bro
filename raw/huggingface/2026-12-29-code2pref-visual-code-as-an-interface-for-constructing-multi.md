---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.45136
url: https://huggingface.co/papers/2612.45136
arxiv_url: https://arxiv.org/abs/2612.45136
date: 2026-12-29
---

# Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference

Reward models are essential for evaluating and aligning visual generative models, and their reliability is largely determined by the preference data used to train them. Human preference datasets are costly to collect and typically rely on post-hoc comparisons of sampled images, which provide limited supervision on specific failure modes. Meanwhile, recent methods that extract rubrics or synthesize negatives through natural language offer no direct check in the visual space. To address these limitations, we introduce Code2Pref, which uses visual code as an interface for constructing multimodal preference data. Building on SVG programs that render directly into images while exposing visual attributes as editable structure, Code2Pref derives executable constraints from a prompt, generates preference pairs through controlled edits of a program or constraint-based ranking of independent samples, and screens the pairs through code and visual checks. The code-level differences further supervise the reward model's reasoning during training. Experiments show that code-constructed preferences transfer to general visual domains: (1) as an evaluator, Code2Pref improves the overall accuracy of two VLM backbones across five preference benchmarks, outperforming counterparts trained on human preference data and matching or surpassing leading open-source generative reward models; and (2) as an RL reward, it consistently improves a diffusion model in text-to-image generation.
