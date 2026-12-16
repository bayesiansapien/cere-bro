---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.16368
url: https://huggingface.co/papers/2612.16368
arxiv_url: https://arxiv.org/abs/2612.16368
date: 2026-12-15
---

# ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation

Visual-token compression speeds up vision-language models, but the discarded tokens can hold evidence the model needs. Adapting the decoder to the retained tokens helps, yet supervised fine-tuning learns only from reference responses, not from the errors a compressed model makes in its own generations. On-policy self-distillation (OPSD) supervises these generations with a teacher that sees all visual tokens, but its targets can depend on evidence the student no longer has, which can teach the student to hallucinate. We present ResiSight, an OPSD framework that adapts one decoder across visual-token budgets while regulating this guidance. Our key idea is to query the same teacher on each student prefix with all visual tokens and with only the retained ones: since the two views differ only in visual input, their disagreement indicates reliance on removed evidence. A Cross-Budget Compatibility Gate (CBCG) turns this disagreement into a soft weight on full-view supervision, and Paired Hellinger Rescue (PHR) focuses distillation on response positions whose predictions the image stabilizes. On Qwen3.5-9B at 11.1% token retention, ResiSight outperforms the compressed model and six training-based baselines on four benchmarks, even with FastV and PyramidDrop rankings unseen in training. At 1% retention, it improves basic OPSD on three hallucination benchmarks and affirms absent objects less often.
