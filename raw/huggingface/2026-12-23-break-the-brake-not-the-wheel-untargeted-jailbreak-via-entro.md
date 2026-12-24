---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2605.10764
url: https://huggingface.co/papers/2605.10764
arxiv_url: https://arxiv.org/abs/2605.10764
date: 2026-12-23
---

# Break the Brake, Not the Wheel: Untargeted Jailbreak via Entropy Maximization

Recent studies show that gradient-based universal image jailbreaks on vision-language models (VLMs) exhibit little or no cross-model transferability, casting doubt on the feasibility of transferable multimodal jailbreaks. We revisit this conclusion under an untargeted response-form threat model: the harmful textual instruction is kept unchanged, while no fixed prefix or response pattern is enforced. Our preliminary experiment reveals that refusal behavior concentrates at high-entropy tokens during autoregressive decoding, and non-refusal tokens already carry substantial probability mass among the top-ranked candidates before attack. Motivated by this finding, we propose Untargeted Jailbreak via Entropy Maximization (UJEM)-KL, a lightweight attack that maximizes entropy at these decision tokens to flip refusal outcomes, while stabilizing the remaining low-entropy positions to preserve usable generation. Across three VLMs and two safety benchmarks, UJEM-KL achieves competitive white-box attack success rates and consistently improves transferability, while remaining effective under representative defenses. Supplementary evaluations on larger open-source variants and GPT-4o preserve the same relative advantage over more constrained objectives. Our experimental results suggest that overly constrained optimization objectives are an important, yet frequently overlooked, bottleneck to transferable VLM jailbreaks.
