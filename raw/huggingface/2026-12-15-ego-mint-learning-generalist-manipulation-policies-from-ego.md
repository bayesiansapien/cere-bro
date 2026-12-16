---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.19892
url: https://huggingface.co/papers/2612.19892
arxiv_url: https://arxiv.org/abs/2612.19892
date: 2026-12-15
---

# Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data

Training a foundational vision-language-action (VLA) policy across robot demonstrations, human demonstrations, and unlabeled egocentric videos faces embodiment mismatch and asymmetric supervision. Under this heterogeneity, exact trajectories rarely transfer, whereas abstract behaviors do. To this end, we introduce Ego-MINT, trained on 11,128 h of heterogeneous robot and human data. Ego-MINT maps human hands to virtual parallel-jaw grippers, anchors actions in the initial head-camera frame, and encodes videos and actions into a shared coarse-to-fine behavior vocabulary via latent alignment and cross-modal reconstruction. The policy performs next-scale autoregressive behavior-token prediction, trained with adaptive prefixes for videos and full sequences for actions, and uses a flow-matching expert to ground the behavior tokens in continuous actions. Experiments show that Ego-MINT outperforms representative foundation policies such as π_{0.5} and GR00T in multi-task learning across LIBERO, RoboTwin, and RoboCasa365 and achieves significantly stronger out-of-distribution performance. Real-robot experiments show that Ego-MINT learns effectively from new human-robot data mixture.
