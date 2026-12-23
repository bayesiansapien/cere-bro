---
source: farmer/huggingface
farmed: 2026-12-23T12:03:29+05:30
arxiv_id: 2612.31544
url: https://huggingface.co/papers/2612.31544
arxiv_url: https://arxiv.org/abs/2612.31544
date: 2026-12-22
---

# GameCrafter: An Agentic Framework for Multi-Gameplay Game World Generation

Recent advances in generative models and agentic workflows make it increasingly feasible to automate game creation. Existing systems, however, mostly produce isolated assets, scenes, or games built around a single gameplay pattern, and a scene that looks right is often not playable. We present GameCrafter, an agentic framework that turns a prompt into an editable Unreal Engine world in which exploration and boss combat run in one shared runtime and can be viewed from first-person, third-person, and 2.5D cameras. GameCrafter coordinates specialist agents and tools (Tripo, Blender, and Unreal Engine) through a shared specification and an artifact dependency graph, builds environments and characters together with the executable structure they need, such as route plans, whitebox proxies, rigs, and animations, and closes the loop with visual review and automated playtests that repair only the responsible artifact. The verified worlds also yield aligned RGB, whitebox, depth, semantic, and skeleton observations. On a ten-task benchmark scored by a VLM judge, GameCrafter reaches 87.77 overall against 80.14 for the strongest baseline; core mechanics are on par, and most of the gain comes from art and presentation (73.04 vs. 52.81).
