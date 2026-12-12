---
source: farmer/huggingface
farmed: 2026-12-12T17:23:57.767700+00:00
arxiv_id: 2612.17162
url: https://huggingface.co/papers/2612.17162
arxiv_url: https://arxiv.org/abs/2612.17162
date: 2026-12-11
---

# DONK: Multiplayer World Models with Generative World State

Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions. Existing approaches either leave physical state implicit in visual features or separate its evolution from video generation through an external state model. We present DONK, a multiplayer world model that jointly generates multi-view video and explicit entity states. Shared-state diffusion represents each entity as a token in a shared state row and denoises these tokens together with the video in one network. This formulation couples physical dynamics with visual synthesis, grounds all views in a common world state, and enables state readout and editing throughout a rollout. Shared-state distillation combines flow-map learning with on-policy distribution matching to produce video and state in a single step, and aligns every view with the generated state. On four-player Rocket League, our method achieves state-of-the-art performance, and its one-step model runs in real time while surpassing every compared method in visual quality, control, and cross-view consistency and giving the best one-minute rollouts. Edits of the generated state carry over to all four views, and experiments on Counter-Strike 2 show that the same design transfers to a second multiplayer game.
