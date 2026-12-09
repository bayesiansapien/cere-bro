---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.09309
url: https://huggingface.co/papers/2612.09309
arxiv_url: https://arxiv.org/abs/2612.09309
date: 2026-12-08
---

# All Strong Chess AIs Are Alike: Evidence for the Platonic Representation Hypothesis

The Platonic Representation Hypothesis posits that as neural networks become more capable, their internal representations converge toward a shared model of the world that generated their data, regardless of architectures, objectives, or modalities. Chess is a natural testbed: positions have ground truth value, and public models differ widely in training data, training objective (human imitation, self-play, distillation), architecture (square-token transformers, a convolutional network, a transformer that reads the position as text), and size. We began with the hypothesis that outcome-trained networks would build better machinery to recognize tempting blunders than imitation-trained ones. This prediction failed. The decodability of blunders from a model's activations follows playing strength, not training regime. We then directly tested the convergence of representations: (i) In middle layers, nearest neighbors are shared by each pair of models. (ii) A single learned linear map stitches the early layers of one model into the late layers of another, including a convolutional neural network stitched with a transformer, and the stitched models remain strong. (iii) Highly similar attention heads are learned independently across square-token transformers. (iv) Two networks with different architectures and data grow increasingly aligned with each other as they train. Together, these results indicate that strong chess models, however built, converge on a shared internal representation of the board, evidence for the Platonic Hypothesis in a controlled domain. Whether expert human brains converge on the same representations is an important open question, with early brain imaging evidence suggesting they do.
