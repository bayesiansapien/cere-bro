---
source: farmer/huggingface
farmed: 2026-12-19T05:05:45Z
arxiv_id: 2612.28106
url: https://huggingface.co/papers/2612.28106
arxiv_url: https://arxiv.org/abs/2612.28106
date: 2026-12-18
---

# DECIDE Benchmark: Decision Evaluation in Calls

Voice AI call systems are rapidly transforming from scripted interactive voice response menus to smarter systems that can hold human-like conversations. They are getting widely adopted in customer-facing settings like banking, finance and healthcare. A majority of voice AI systems work on a cascaded architecture, where an automatic speech recognition (ASR) model transcribes the speech to text, and the downstream decisions are made using the transcribed text. The agent never makes use of the audio signals directly, thereby losing out on prosodic and other acoustic cues. The current LALMs can process these audio signals, but are way too expensive in terms of both cost and latency, which are of utmost importance in a voice AI setting. Audio decision models offer a more efficient and cheaper way to integrate acoustic signals directly in a voice AI system. We introduce DECIDE, a benchmark for evaluating audio decision models on grounded tasks with real-world complexity. We used 570 production AI-human call recordings to create 4867 questions covering tasks like business intent, intent routing, tool selection, turn-taking and voice properties. These questions are based on clips with durations ranging from 3 seconds to 25 seconds, extracted from these AI-human call recordings.
