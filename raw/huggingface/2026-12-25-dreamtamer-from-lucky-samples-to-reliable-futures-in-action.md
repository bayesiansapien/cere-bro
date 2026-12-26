---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.39173
url: https://huggingface.co/papers/2612.39173
arxiv_url: https://arxiv.org/abs/2612.39173
date: 2026-12-25
---

# DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models

Action-conditioned world models (ACWMs) predict future observations from past frames and robot actions, and are increasingly used in place of real-world interaction for policy learning, planning, and evaluation. In these settings, a prediction is useful only if it faithfully reflects the consequences of the given actions. We observe that pretrained ACWMs frequently violate this requirement: under identical observations and actions, changing only the sampling seed can alter the predicted interaction outcome. By branching the denoising trajectory, we find that this variation originates mainly in the early denoising steps, which determine the interaction, whereas later steps primarily affect visual detail. We further find that post-training with an image-similarity reward alone can be exploited: the model learns to suppress hard-to-predict arm motion, which raises the reward while contradicting the given actions. Motivated by these findings, we propose DreamTamer, a reinforcement learning (RL) post-training method that decides where to learn, by concentrating optimization on the outcome-determining early steps, and what to learn, by combining visual similarity with a motion reward and penalizing low-quality samples. On Ctrl-World, DreamDojo, and Genie Envisioner, DreamTamer improves both mean and worst-of-four prediction quality and substantially reduces variance across seeds. Ablations show that each component contributes and that DreamTamer outperforms Flow-GRPO-fast with fewer training steps. Experiments on real-robot trajectories from RoboArena show that its predictions preserve the outcome of the real execution more often, raising success recall from 72.7\% (Ctrl-World) and 81.3\% (PersistWorld) to 90.6\%. All training and evaluation code and model checkpoints are publicly available at https://github.com/robbyant-research/DreamTamer.
