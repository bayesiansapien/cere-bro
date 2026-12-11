---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.15486
url: https://huggingface.co/papers/2612.15486
arxiv_url: https://arxiv.org/abs/2612.15486
date: 2026-12-10
---

# CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction

Recovering fine geometric detail such as thin structures and sharp object boundaries from videos remains a key challenge for feed-forward 3D and 4D reconstruction models. Reconstruction quality is ultimately bounded by representation quality: No decoder can recover fine details that were never captured by the encoder, regardless of query density. We introduce CROSSBOW, an efficient, lightweight adapter that refines the representation of a frozen, pretrained reconstruction model and thereby enabling fine-grained high-resolution reconstruction. Our core innovation is to decouple high-resolution spatial detail from multi-frame reasoning, by injecting features from a frozen 2D foundation model into intermediate encoder blocks. This enables the frozen decoder to read out sharp, high-resolution geometry without costly retraining and bypassing the need for scarce and expensive high-resolution 3D and 4D data. Applied to D4RT and without additional high-resolution supervision, CROSSBOW improves video depth and point map accuracy, yielding remarkably sharp geometry that recovers thin structures, separates visually similar surfaces, and delineates clean object boundaries against the sky.
