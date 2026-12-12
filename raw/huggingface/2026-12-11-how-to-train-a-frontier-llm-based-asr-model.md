---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.15931
url: https://huggingface.co/papers/2612.15931
arxiv_url: https://arxiv.org/abs/2612.15931
date: 2026-12-11
---

# How to Train a Frontier LLM-based ASR Model

Public Automatic Speech Recognition (ASR) leaderboards are dominated by systems that attach an acoustic encoder to a pre-trained large language model (LLM). These models' training stages mirror those of LLMs: pre-training, supervised fine-tuning (SFT), and reinforcement learning (RL). Yet progress in state-of-the-art (SoTA) ASR models is almost exclusively documented through technical reports that omit many training and ablation details, leaving it unclear which decisions drive frontier performance. To address this gap in the literature, we build one such system end to end: CTC pre-training of the acoustic encoder, SFT of an adapter and language model decoder, and RL post-training of the decoder with GRPO. At each stage, we ablate and sweep the design space, reporting which architecture and training choices improve or degrade word error rate. The resulting model achieves SoTA performance on English ASR among competing systems in the 1-billion-parameter class.
