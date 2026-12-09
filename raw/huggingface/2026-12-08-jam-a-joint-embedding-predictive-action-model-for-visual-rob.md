---
source: farmer/huggingface
farmed: 2026-12-09T11:17:32.455064+05:30
arxiv_id: 2612.10944
url: https://huggingface.co/papers/2612.10944
arxiv_url: https://arxiv.org/abs/2612.10944
date: 2026-12-08
---

# JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control

World action models (WAMs) provide temporal supervision for robot control by predicting how observations evolve in demonstrations. Existing approaches, however, commonly predict targets in a fixed visual representation space, or rely on costly sampling-based planning over visual goals rather than direct language-guided control. We introduce JAM, a Joint-Embedding Predictive Action Model for multi-view, language-guided robot control that encodes each observation into a single state token for causal modeling over the observation history. Trained end-to-end with transition and action losses, JAM learns a single representation for both dynamics and control. Within this embedding space, the shared causal predictor serves as both a world model and a control policy. Given an action segment, it forecasts the next state transition; given a language instruction, it jointly generates an action chunk and predicts the resulting state change. At deployment, our 0.09B policy generates action chunks in closed loop from RGB observations and language instructions, without proprioceptive input. With a single forward pass per chunk, it runs 10.1x and 20.1x faster than pi0.5 and Fast-WAM, respectively, while achieving 98.4% average success on LIBERO. On RoboTwin 2.0, a 0.37B variant reaches 84.64% average success.
