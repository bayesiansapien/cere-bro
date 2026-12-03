---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2611.39674
url: https://huggingface.co/papers/2611.39674
arxiv_url: https://arxiv.org/abs/2611.39674
date: 2026-12-02
---

# One Offset, Many Models: A Weight-Space Audit of Decision Models

Dozens of groups release small "decision models": open language models fine-tuned to answer a question about a record with one of a few labels. We ask what these separately trained releases have in common. Our Offset Split replaces a release's weight update at every changed matrix by its mean effect, a constant offset that cannot depend on the prompt, and keeps the input-dependent remainder apart. We audit 31 releases from 26 groups on three bases (Qwen3.5-4B, Qwen3.5-2B, Gemma-4-E4B). The offset alone reaches a plateau: +4.5 to +10.7 points on the Decision Index in 20 of the 22 releases that gain 8 to 25 points. It is sufficient, not necessary: without its offset, a release keeps a median 94% of its gain. Offsets of different groups point the same way, help the same benchmarks and can be exchanged. Their average, a Shared Offset added to an untouched base, gains +8.8 to +10.5 points with no training, where a fitted bias on the label logits gains at most +1.2. Fine-tunes for other purposes lack it, and our label-only adapters reach it and little more. What the strongest releases add is input-dependent and specific to each model.
