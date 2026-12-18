---
source: farmer/huggingface
farmed: 2026-12-18T13:46:50.160803+05:30
arxiv_id: 2612.24998
url: https://huggingface.co/papers/2612.24998
arxiv_url: https://arxiv.org/abs/2612.24998
date: 2026-12-17
---

# Grounding Dexterous World Action Models in Physical Representations

World action models (WAMs) learn robot policies from the physical priors of video generators by jointly predicting future videos and actions, yet leave the correspondence between the two to be learned implicitly. This suffices for parallel grippers, whose actions translate almost directly into visible motion, but breaks down for dexterous hands, where pixels reflect an action only through hand-object interaction and finger articulation, two processes that images expose only partially. Our key insight is that dexterous video-action correspondence can be physically factorized along these two processes, rather than inferred from underdetermined pixel observations. We present Sage-DexMan, a physically grounded world action model for dexterous manipulation that jointly predicts the chain mediating this correspondence: video, 3D point flow of hand-object interaction, kinematically defined hand topology, and robot actions. Camera projection, local 3D motion, and forward kinematics constrain the three adjacent links, respectively, holding every joint command accountable for the hand and object motion it produces. On 22 simulated and six real-world dexterous manipulation tasks, Sage-DexMan outperforms state-of-the-art VLAs and WAMs, with absolute gains in average success rate over the strongest baseline of 5.6 percentage points in simulation and 16.7 percentage points in real-world experiments.
