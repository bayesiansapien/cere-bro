---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.09279
url: https://huggingface.co/papers/2612.09279
arxiv_url: https://arxiv.org/abs/2612.09279
date: 2026-12-10
---

# Fisher-Weighted Riemannian Model Merging for Orthogonal Finetuning

Model merging combines several finetuned experts into a single set of weights, but most merging methods assume a Euclidean weight space. In Orthogonal Finetuning (OFT), adapters lie on the Riemannian manifold SO(n), calling for the need of geometrically principled merging methods that give a full geometric treatment to tasks. In this work, we generalize a framework that allows for deriving well-known Euclidean merge rules to when model weights naturally belong to a Riemannian manifold, leading to the notion of tangent space task vectors. We present two derivations of the framework, expanding the stationarity conditions around the finetuned and around the pretrained weights, and replace the Hessians by diagonal empirical Fisher Information Matrices (FIM) of the autoregressive next-token-prediction losses. The resulting merging rules generalize their Euclidean counterparts and recover a simple Lie algebra average when all tasks share the same isotropic curvature. We release 24 OFT finetunes covering twelve generative tasks on Llama 3.1 8B and Qwen 2.5 3B and verify that they live in the same convex normal neighborhood and that the finetuned and pretrained weights are geodesically mode-connected. Finally, the experiments find that the diagonal Riemannian version of Fisher merging achieves the best average performance, driven by a few sensitive tasks, against five baselines on both backbones and remains stable as we progressively incorporate more tasks to the merge as compared to assuming isotropic task curvature.
