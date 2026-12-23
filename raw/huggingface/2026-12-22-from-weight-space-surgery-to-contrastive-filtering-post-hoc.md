---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.31817
url: https://huggingface.co/papers/2612.31817
arxiv_url: https://arxiv.org/abs/2612.31817
date: 2026-12-22
---

# From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift

LoRA fine-tuning rapidly adapts open-weight language models to new domains, but often harms general reasoning, instruction following, and safety alignment. Recent weight-space programming agents perform gradient-free weight updates based on internal activations to correct small synthetic bugs, yet it remained unclear whether they scale to multi-billion-parameter LLMs or yield a reusable algorithm. We evaluate autonomous weight-editing agents on 4B-27B LLMs for programmatic CAD generation under a held-out evaluation protocol. Gradient-free weight editing fails to bootstrap new CAD skills from scratch, but effectively corrects catastrophic fine-tuning drift on 4B, 8B, and 27B models, reducing general-text KL drift by up to 94% while maintaining task accuracy. Auditing these runs shows that independent agent runs converge on the same closed-form operator on the LoRA input factor, which we formalize as Contrastive Covariance Filtering (CCF). Using domain and general activation covariances from a single forward pass, CCF computes a closed-form filter that retains domain behavior while suppressing general drift in minutes on one GPU without retraining. We evaluate CCF across three domains and three seeds each: programmatic CAD on 4B-27B models, MetaMathQA math on Llama-3.2-1B, and Dolly-15k safety on Qwen3.5-4B. Compared to WiSE-FT, CCF achieves up to 17.9x lower KL at higher CAD accuracy and 93% less WikiText-2 forgetting on math. On safety, it restores HEx-PHI alignment from 46.7% to 95.3%, and across benchmarks it outperforms Safe LoRA and training-time subspace baselines.
