---
source: farmer/huggingface
farmed: 2026-12-05T06:06:37.830273+00:00
arxiv_id: 2612.00725
url: https://huggingface.co/papers/2612.00725
arxiv_url: https://arxiv.org/abs/2612.00725
date: 2026-12-04
---

# PuzzleMixEscape: Let Multimodal Large Language Models Explore, Think, and Act

As multimodal large language models (MLLMs) move from static perception into embodied agents, they must do more than interpret a curated frame: they must actively explore an environment, synthesize scattered clues, and act reliably as their own interventions reshape the world. Yet existing benchmarks rarely disentangle whether an agent fails to find evidence, reason over it, or execute multi-stage dependencies. We introduce PuzzleMixEscape, an interactive 3D escape-room benchmark of 94 levels spanning six core capabilities and four difficulty tiers that cross exploration scope with puzzle complexity. Across six frontier MLLMs, we uncover a striking knowing--doing chasm: models readily solve standalone puzzles---and reach up to 81.8% escape rates when clues are localized---yet collapse to 9.1% when complex puzzles must be solved alongside extensive exploration, whereas human players escape every level. Trajectory diagnostics show that models usually locate key clues and act purposefully, but struggle to perceive failed physical actions visually and to sustain multi-stage plans. To mitigate long-horizon state loss, we propose CoordMem, an evidence-grounded memory architecture that decouples memory curation from action selection; selectively surfacing task-relevant context lifts escape rate by +4.2%, whereas dumping full memory yields zero gain.
