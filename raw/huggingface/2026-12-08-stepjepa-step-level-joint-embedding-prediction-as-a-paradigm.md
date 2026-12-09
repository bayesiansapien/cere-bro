---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2611.40377
url: https://huggingface.co/papers/2611.40377
arxiv_url: https://arxiv.org/abs/2611.40377
date: 2026-12-08
---

# StepJEPA: Step-Level Joint-Embedding Prediction as a Paradigm for Adaptive Latent Reasoning in Language Models

Chain-of-thought (CoT) reasons one token at a time, and latent methods that skip the tokens think in a fixed number of slots, so neither can simply think longer when a problem is deeper than anything seen in training. We introduce StepJEPA, which makes one logical step the unit of latent reasoning. A single causal transformer trained with a Joint-Embedding Predictive Architecture (JEPA) objective predicts the next step in representation space, adds one latent step per logical step, halts when done, and can decode any step back to text, with under 1% extra parameters. Trained from scratch, a StepJEPA with 19M non-embedding parameters learns deductive proofs (ProntoQA) to 98.6% across five seeds, while CoT and every latent baseline stay at chance. On arithmetic problems deeper than any seen in training, its lead grows with scale: with a 1B Llama-3.2 backbone, it beats CoT by 25.0 points without writing a single reasoning token. Removing only the JEPA loss erases these gains, and probing each step shows that predicting transitions in representation space preserves the intermediate values the model must carry from step to step. StepJEPA is the strongest matched latent reasoner in almost every setting we test and needs 3.2x fewer forward passes than CoT, which keeps an edge on natural-language word problems that we trace to the limited working memory of a compact latent state. Taken together, the results indicate the potential for adaptive latent thinking as a paradigm shift in how language models learn to reason.
