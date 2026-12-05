---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.05855
url: https://huggingface.co/papers/2612.05855
arxiv_url: https://arxiv.org/abs/2612.05855
date: 2026-12-04
---

# PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs

Correct answers alone do not establish whether omni-modal large language models (omni-MLLMs) identify the audiovisual evidence supporting their predictions. We introduce PunctumOmni, a dataset constructed entirely with open-weight models that provides explicit supervision for temporal evidence grounding and answer prediction, together with PunctumOmni-Bench, a human-reviewed benchmark that jointly challenges both capabilities. Using the PunctumOmni dataset, we also develop PunctumOmni models through supervised fine-tuning (SFT) of Qwen2.5-Omni, Qwen3-Omni, and MiniCPM-o-4.5, and reinforcement learning (RL) of Qwen2.5-Omni, improving temporal evidence grounding and joint answer--evidence performance. On PunctumOmni-Bench, our Qwen2.5-Omni-based PunctumOmni model trained with SFT followed by RL achieves 38.02% mIoU, improving temporal evidence grounding by 29.93 percentage points over the base model and surpassing Gemini-2.5-Pro and Gemini-3.5-Flash by 13.41 and 5.27 percentage points, respectively. Extensive evaluations on external benchmarks demonstrate temporal grounding transfer and gains in answer accuracy. PunctumOmni-Bench remains challenging, with the best evaluated model achieving only 38.02% mIoU.
