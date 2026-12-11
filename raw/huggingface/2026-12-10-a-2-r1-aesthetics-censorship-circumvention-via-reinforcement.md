---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.14375
url: https://huggingface.co/papers/2612.14375
arxiv_url: https://arxiv.org/abs/2612.14375
date: 2026-12-10
---

# A^2-R1: Aesthetics Censorship Circumvention via Reinforcement Learning

Text-to-image (T2I) models tuned for mainstream beauty often block users from making raw or ``ugly'' (anti-aesthetic) images, a form of aesthetic censorship. Existing fixes need negative prompts or model edits, which many APIs and distilled models do not support. We build ACC-Bench (17 anti-aesthetic dimensions) and A^2-R1, a prompt rewriter trained with reinforcement learning (DAPO) to turn user requests into positive-only prompts for a frozen generator. On Z-Image-Turbo, A^2-R1 gets the highest dimension score (4.124) and lowest HPSv3 (7.898), beating base rewriters and fixed negative guidance (NAG) on anti-aesthetic strength; pairing it with NAG brings further gains where supported. It also generalizes to unseen styles, transfers across generators to varying degrees, and does not spontaneously generate unsafe images.
