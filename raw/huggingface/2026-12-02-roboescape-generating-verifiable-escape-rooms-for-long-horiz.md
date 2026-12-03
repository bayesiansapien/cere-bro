---
source: farmer/huggingface
farmed: 2026-12-03T10:37:00+05:30
arxiv_id: 2612.02012
url: https://huggingface.co/papers/2612.02012
arxiv_url: https://arxiv.org/abs/2612.02012
date: 2026-12-02
---

# RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents

Evaluating robot-use agents on long-horizon tasks requires diverse physical environments with verifiable solutions and outcomes. We introduce RoboEscape, a framework for generating verifiable escape rooms for robot-use agents. To escape, an agent must explore rooms, discover and combine clues, operate physical mechanisms, and avoid irreversible mistakes. RoboEscape generates candidate levels by composing reusable mechanisms and validates them through symbolic planning and physical execution in Isaac Sim. The symbolic representation also enables automatic progress measurement and failure analysis. We evaluate 11 models over 560 scored attempts, with all models tested on 20 single-room levels and four on the full set of 100 levels across five difficulty tiers. The best observed escape rates are 60% on single-room levels and 18.8% on multi-room levels, revealing substantial challenges in long-horizon reasoning and physical interaction.
