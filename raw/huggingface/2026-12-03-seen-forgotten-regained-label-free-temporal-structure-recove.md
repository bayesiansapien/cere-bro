---
source: farmer/huggingface
farmed: 2026-12-04T05:05:26.131948+00:00
arxiv_id: 2612.03034
url: https://huggingface.co/papers/2612.03034
arxiv_url: https://arxiv.org/abs/2612.03034
date: 2026-12-03
---

# Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs

Shown two videos with the same content but different temporal structure, Multimodal LLMs (MLLMs) struggle to tell them apart. Motivated by the Platonic Representation Hypothesis, we ask: is the temporal information captured by the vision encoder preserved throughout all layers of the language decoder? To this end, we measure the alignment between the visual representations from the MLLM's vision encoder and its language decoder and find that alignment is weak, especially in the LLM decoder's middle layers. Building on this, we test if increasing this alignment improves temporal reasoning, and propose ReGAIN, a self-supervised fine-tuning method that requires no architectural changes. Across six MLLMs, our method yields gains of up to +7.2% on the TimeBlind benchmark and an average gain of +4.4% across five benchmarks on Molmo2-4B. Notably, without using any labels, our method nearly doubles the gains of supervised fine-tuning on the same videos, and further improves on post-trained models for temporal understanding. These results suggest that the Platonic Representation Hypothesis could be used as a practical lever for improving reasoning in MLLMs.
