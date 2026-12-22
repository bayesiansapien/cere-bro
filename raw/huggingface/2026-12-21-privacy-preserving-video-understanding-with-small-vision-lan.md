---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.08468
url: https://huggingface.co/papers/2612.08468
arxiv_url: https://arxiv.org/abs/2612.08468
date: 2026-12-21
---

# Privacy-Preserving Video Understanding with Small Vision-Language Models

Recent advances in vision-language models (VLMs) enable smart home systems to understand human activities. Collaborative inference keeps raw video local by sending an embedding from the device to the cloud. However, this embedding can still reveal identity, location, and links across recordings. We propose a privacy-preserving framework in which a small on-device VLM encoder learns to produce privacy-protected video embeddings for a frozen cloud VLM decoder that answers approved action and object questions. We introduce a Linkability Suppression Loss (LSL) that combines action conditioning and an explicit stopping rule to discourage same-recording matching, while action supervision and decoder consistency retain task information. Experiments on Charades and Toyota Smarthome show reduced identification and recording linkage for people excluded from encoder training and model selection. On Toyota, clip re-identification falls from 0.840 to 0.310, while action accuracy remains close to the baseline (0.626 versus 0.636). These privacy gains persist when attackers combine multiple clips or adapt the cloud decoder to recover private information. On Charades, the cloud decoder also answers approved questions not used during training.
