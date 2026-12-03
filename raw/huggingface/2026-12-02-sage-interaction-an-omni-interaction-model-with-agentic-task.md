---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.02084
url: https://huggingface.co/papers/2612.02084
arxiv_url: https://arxiv.org/abs/2612.02084
date: 2026-12-02
---

# Sage-Interaction, an Omni Interaction Model with Agentic Task Delegation

Assistants for everyday life and scientific work must engage with users in real time while carrying out tasks that can take substantially longer than a conversational response. We present Sage-Interaction, an interaction omni-model that combines full-duplex communication with agentic task delegation through asynchronous background execution. To train Sage-Interaction, we develop a role-playing multi-agent system that generates interaction data from real-world scenarios, such as travel planning and scientific calculation. We further introduce an asymmetric objective for audio-video supervision to account for denser audio signals and sparser video signals. At inference time, a real-time frontend delegates longer-running tasks to a backend while continuing to interact with the user; the frontend then incorporates returned results into the ongoing conversation. Across full-duplex audio evaluations, Sage-Interaction achieves state-of-the-art performance on FD-Bench V1.5 with an aggregate score of 80.73 and a turn-taking latency of 1.29 seconds. It also achieves strong performance on streaming video understanding, leading open-source video models. On agentic tasks, it achieves state-of-the-art delegation F1 on Daily Delegation, with a time-to-speech latency of 1.02 seconds.
