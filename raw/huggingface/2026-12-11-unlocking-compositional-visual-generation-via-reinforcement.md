---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.16496
url: https://huggingface.co/papers/2612.16496
arxiv_url: https://arxiv.org/abs/2612.16496
date: 2026-12-11
---

# Unlocking Compositional Visual Generation via Reinforcement Learning

We introduce Imago, an online reinforcement learning (RL) post-training recipe for compositional text-to-image (T2I) generation. While online RL can unlock latent compositional capability in pretrained T2I models, prior work centers on policy objectives and leaves evaluation, rewards, prompt corpora, and rollout sampling insufficiently explored. We first audit existing benchmarks and aesthetic metrics to build a length-stratified evaluation suite with an independent visual-appeal metric. Under this controlled protocol, preference-trained rewards may induce reward hacking; what works instead is zero-shot probability-weighted scoring (ProbScore) from a compact multimodal LLM (MLLM), which outperforms preference-trained and prompt-likelihood rewards without requiring larger backbones. Treating the prompt corpus as the RL environment, we construct scene-graph-controlled corpora and show that a two-stage short-to-long curriculum outperforms single-stage training and naive mixing. To improve rollout efficiency and diversity, we combine prefix-sharing tree sampling with training-free feature modulation and velocity norm regularization, cutting compute and gradient variance while raising accuracy. Collectively, applying this recipe yields Imago-2B, -4B, -6B, and -8B without sacrificing visual appeal, establishing open-source state-of-the-art results at 6B and 8B while closely approaching Nano-Banana~2. We release our code, prompt corpora, evaluation infrastructure, and model weights as an open recipe for T2I RL post-training.
