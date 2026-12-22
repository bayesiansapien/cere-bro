---
source: farmer/huggingface
farmed: 2026-12-22T10:34:23.572028+05:30
arxiv_id: 2612.13841
url: https://huggingface.co/papers/2612.13841
arxiv_url: https://arxiv.org/abs/2612.13841
date: 2026-12-21
---

# Cloning Atari Worlds: Learning Games in the Weights

Can a world model clone Atari games inside its weights faithfully enough to replace the original simulator? Such a clone would turn interaction data into a reusable environment for sustained play and policy learning. We introduce Cloning Atari Worlds (Claws), which learns neural game simulators from interaction data. Evaluation with agents unseen during world-model training covers 17,290 complete episodes across 26 Atari games, with episodes lasting up to 20,000 frames. Claws achieves 99.999% exact next-state prediction accuracy across 119 million frames, with 93.4% of complete episodes reproduced without a single incorrect state from the first frame to the last. Agents trained entirely within Claws transfer directly to the original games, matching the performance of agents trained in those games. The key is to commit predicted states to discrete values at every step. Correctly recovered states carry no residual approximation error into subsequent transitions, allowing models trained on single-step transitions to sustain exact rollouts for thousands of steps. These results demonstrate the feasibility of world cloning through learning and highlight its promise for building world models that can serve as simulators themselves.
