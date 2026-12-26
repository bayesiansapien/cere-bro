---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.37326
url: https://huggingface.co/papers/2612.37326
arxiv_url: https://arxiv.org/abs/2612.37326
date: 2026-12-25
---

# SafeJev: Toward Scalable Monitoring through Question-Conditioned Activation Monitoring

A safety monitor may need to check the same conversation for several behaviours, including some that are hard to infer from the reply alone. SafeJev-9B compresses a frozen language model's activations once and scores a batch of trained yes/no questions over the resulting vectors. Across six detection tasks on Llama-3.3-70B, it achieves a mean AUROC of 0.768 versus 0.692 for a prompted probe. The gain comes from detecting knowledge denial (0.873 versus 0.378). Without that task the means are 0.748 and 0.755, and SafeJev-9B performs near chance on the related forced-choice task (0.541). Multilayer perceptron heads nearly match the reader's mean (0.764), but none of twelve linear or neural classifier checkpoints exceeds 0.75 on knowledge denial. At 90% test recall on three smaller targets, the reader raises fewer off-target alarms than a linear probe trained with the same labels. Scoring five questions together takes 69.7 ms versus 320.9 ms in separate passes. Capture and transfer add 1.2 ms to the 70B target's 59.5 ms forward pass. These results identify when a shared reader helps and what it costs to run several trained checks.
