---
source: farmer/huggingface
farmed: 2026-12-31T01:22:11+05:30
arxiv_id: 2612.38166
url: https://huggingface.co/papers/2612.38166
arxiv_url: https://arxiv.org/abs/2612.38166
date: 2026-12-28
---

# AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills

Many audio applications need fast decisions, for example about who is speaking, how, and where, rather than transcripts. Recent JEV models make audio decisions in a single forward pass, without decoding an answer. Training a JEV model, however, remains a challenge: when new skills are added with adapters and no replay, the model stops listening. We propose AF-JEV (Audio-Faithful JEV), a JEV model built on the open-weight Muse Spark Open and trained with Prosody-Contrast Replay (PCR); it performs selection, binary judgement, and scoring through three primitives: Choice, Noul, and Score. Rather than replaying more generic data, PCR selects replay data that makes the model listen: within the same compute budget, it replaces part of the replay with stress items whose answer depends on the emphasis. AF-JEV improves same-text stress pairs by +5.2 points over matched replay with no detectable penalty to other skills. Extended to 53 tasks, it matches or outperforms AudioJev, Qwen-Audio-Jev, and Optio-Audio-Jev on all directly comparable benchmark configurations. Experiments on Qwen2-Audio further confirm that PCR is model-agnostic. What is replayed, not only how much, decides whether a JEV model keeps listening.
