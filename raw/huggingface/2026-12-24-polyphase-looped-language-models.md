---
source: farmer/huggingface
farmed: 2026-12-25T18:53:22+05:30
arxiv_id: 2612.39608
url: https://huggingface.co/papers/2612.39608
arxiv_url: https://arxiv.org/abs/2612.39608
date: 2026-12-24
---

# Polyphase Looped Language Models

A language model can be viewed as a latent-variable model that infers a latent state from the context and decodes the next token from it. Looped language models use looping as an inductive bias for this inference. They apply one block of layers to the latent state repeatedly, so that the state converges before the next token is decoded, in the hope of better reasoning. No matter how many rounds the loop runs, the state it converges to is a point estimate of the latent state. People, in contrast, are thought to hold a distribution over explanations of what they observe rather than a single explanation, and to judge from a few samples of it. Inspired by this, we estimate the distribution of the latent state. Sampling the latent state directly is costly, since each sample needs a run of the loop of its own. A polyphase looped language model instead parameterizes a neighborhood of the state that its loop has reached with a sinusoidal embedding of a phase, and computes K states in this neighborhood side by side in one forward pass. It predicts with the average of their next-token distributions and is trained on the negative log-likelihood of this average. From 140M to 1.3B parameters, polyphase models reach a lower validation loss and a higher LAMBADA accuracy and CORE than the looped language model Parcae with the same parameters and training tokens, and their training remains stable without any of the techniques that prior looped language models rely on. A model that decodes one state under the same training is comparable to Parcae. Polyphase models also reach the final loss of Parcae with fewer training tokens and generate tokens faster. Directly after pretraining, they score higher than Parcae on ARC, HellaSwag, PIQA and BBH at every size. After the same post-training on math problems, they solve more problems of GSM8K and MATH-500 at 370M parameters and above.
