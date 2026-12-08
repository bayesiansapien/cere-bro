---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.042074+00:00
arxiv_id: 2612.07331
url: https://huggingface.co/papers/2612.07331
arxiv_url: https://arxiv.org/abs/2612.07331
date: 2026-12-07
---

# Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models

That a refused attack colours later answers is expected of a model that reads the whole conversation; what carries it forward inside the model, and whether its cost can be removed without losing its protection, is unknown. Here we trace this carry-over to a compact neural circuit in eight open-weight models. After a harmful request or jailbreak attempt is refused, the same user's later harmless requests are refused more often, in real and in controlled conversations. The cause is a suspicion of the user, inferred from the user's actions rather than from their statements about themselves, that leaves the representation of the new request unchanged. A few attention heads that read past user turns drive late-layer neurons that shift every request towards refusal where the answer is produced, and excess refusals after real jailbreak attempts pass through the same site. The suspicion is also a defence: in Llama models it lies along the direction that refuses jailbreaks which split a harmful goal into harmless-looking steps. Resetting only the subspace that holds it restores harmless answers where the defence lies elsewhere, and checking the model's own output restores the defence where it does not. Over-refusal and protection against decomposed attacks can thus be one internal quantity, and locating it is what allows the cost to be removed without giving up the protection.
