---
source: farmer/huggingface
farmed: 2026-12-24T05:04:31+00:00
arxiv_id: 2612.34680
url: https://huggingface.co/papers/2612.34680
arxiv_url: https://arxiv.org/abs/2612.34680
date: 2026-12-23
---

# Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents

Concept models first write a compact latent that fixes what an answer will say, then decode it into text. They are judged by that text, which hides whether a failure lies in the latent or in the generator that predicts it. We measure the two apart. Decoding the encoded reference answer, we ask how many entropy-coded bits a latent needs to reach a given task score, and whether changing one symbol changes only the text it describes. We also propose Discrete Step Codes (DiSC): one discrete gist code per answer and a small trace code per step, learned by reconstruction through a decoder that writes all steps in parallel. What a code is attached to matters. On grade-school derivations, the same model at the same size recovers 47.9% of the answers when its codes follow the steps and 17.2% when they follow fixed runs of positions, and NCM, which codes runs of positions, needs 12.7 times the bits of DiSC to reach its score (4.2 times on stories, 1.89 times on news summaries). On derivations and stories, editing one trace code rewrites its step and, by design, no other. Generating from the prompt is the open problem. DiSC is close to a masked diffusion model of its size on derivations and behind autoregressive models on all three tasks, because its planners spend several times the bits a token model needs for the whole answer: the codes are easy to decode and hard to predict.
