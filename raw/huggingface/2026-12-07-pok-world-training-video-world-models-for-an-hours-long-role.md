---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.039742+00:00
arxiv_id: 2612.07628
url: https://huggingface.co/papers/2612.07628
arxiv_url: https://arxiv.org/abs/2612.07628
date: 2026-12-07
---

# PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game

Video world models show plausible generation following interactive inputs, yet their outcomes can disagree with distant history. To our knowledge, we are the first to study this gap over hours of play: in Pokémon Emerald, choices made minutes to hours earlier determine what appears on screen or whether a story event should occur. Lacking such a benchmark, we construct PokéLogic from gameplay annotated with program state, testing input effects, persistence and history-dependent events, including whether the model recalls the Pokémon chosen at the start (the partner) and starts story events consistent with past gameplay. Using this benchmark, we find that standard training fails on long-context game logic and propose PokéWorld, a three-stage training recipe: (1) pretraining on short clips, (2) stateful training and (3) paired rollout training. Stateful training carries the model's state through whole playthroughs to train recall of past facts, and paired rollout training teaches their use in story events by letting it continue from its own frames after two histories that require different outcomes. In closed-loop tests initialized from recorded history, our recipe improves partner recall from 31% to 91% and the history score from 1% to 86%, compared with standard training of the same backbone on the same data and training ticks. We also provide extensive analyses, probing how game logic evolves inside the model.
