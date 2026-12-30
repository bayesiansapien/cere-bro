---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.21216
url: https://huggingface.co/papers/2612.21216
arxiv_url: https://arxiv.org/abs/2612.21216
date: 2026-12-29
---

# Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs

A large language model (LLM) can comply with a behavioral instruction in form while substantially altering its substance. We identify covert behavioral attenuation, a phenomenon in which models systematically soften requested social behaviors without explicitly refusing, rendering this deviation invisible to refusal-based evaluations. We introduce RAGE, a framework grounded in social psychology for specifying, eliciting, and evaluating antagonistic behavior across six behavioral categories, three intensity levels, and six interactional tactics. Across 18 LLMs, four models from two providers exhibited covert attenuation of antagonistic behavior despite a 0% refusal rate, a pattern independently confirmed by human raters. Attenuation was selective, with models softening overt aggression while faithfully reproducing manipulative behaviors such as gaslighting and condescension. Across 40,320 conversational responses, 10 of 12 models reverted toward cooperative behavior once persona instructions were withdrawn. While activation steering failed to sustain antagonism across turns, fine-tuning on conversations from models that maintained their personas established persistence across four model families, at the cost of increased over-refusal on benign requests in both models tested for this effect. Our findings establish behavioral fidelity and conversational persistence as distinct, measurable dimensions of LLM controllability that conventional refusal metrics overlook.
