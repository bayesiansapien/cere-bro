---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.18324
url: https://huggingface.co/papers/2612.18324
arxiv_url: https://arxiv.org/abs/2612.18324
date: 2026-12-15
---

# WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models

Large Audio Language Models (LALMs) must not only generate semantically correct responses but also produce natural, appropriate, and expressive speech. However, compared with specialized text-to-speech (TTS) models, current LALMs still lag in acoustic expressiveness. Transferring specialized TTS capabilities to LALMs is therefore an important direction for improving speech expressiveness. On-policy distillation (OPD) offers a promising approach to this transfer by leveraging teacher feedback on the student's outputs. However, conventional token-level OPD relies on compatible output representations between teacher and student models. Since LALMs and specialized TTS models often employ different speech tokenizers and codebook structures, directly matching their output distributions is challenging. We propose WaveRL, a reinforcement learning framework that uses waveforms as a common interface to distill expressive speech generation capabilities from specialized TTS models into LALMs without requiring shared speech vocabularies or explicit token alignment. Specifically, WaveRL decodes student-generated speech into waveforms and encodes them using a frozen TTS teacher. Given the response text and target expressive conditions, the teacher computes the candidate speech's conditional log likelihood as an acoustic reward. We combine this reward with semantic rewards and speech quality constraints, and employ Group Relative Policy Optimization (GRPO) to optimize the student policy. Experiments on Fun-Audio-Chat-8B and StepAudio2-mini show relative improvements of 8.4\% and 9.1\% in VStyle Overall, and 5.6\% and 4.4\% in EchoMind VES, respectively, over their respective base models. VoiceBench results further show that WaveRL largely preserves general speech understanding and interaction capabilities while improving speech expressiveness.
