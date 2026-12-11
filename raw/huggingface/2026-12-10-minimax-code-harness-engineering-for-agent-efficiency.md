---
source: farmer/huggingface
farmed: 2026-12-11T13:30:36.237715+05:30
arxiv_id: 2612.13801
url: https://huggingface.co/papers/2612.13801
arxiv_url: https://arxiv.org/abs/2612.13801
date: 2026-12-10
---

# MiniMax Code: Harness Engineering for Agent Efficiency

Agent harnesses are often dismissed as thin wrappers around a model, yet running the same M4 checkpoint across eight mainstream coding harnesses on 230 tasks shows that while top-tier scores converge, per-task token cost varies nearly threefold. Because an agent that saves compute by exhausting its user merely shifts the bill into a human attention tax, we formulate whole-system efficiency -- accepted work per unit of scarce resource under a non-inferiority quality gate -- across three human-centered layers: Token Efficiency (eliminating quadratic context re-reading), Attention Efficiency (freeing developers from multi-window supervision via asymmetric model coordination), and Leverage Efficiency (packaging proven workflows into reusable skills, plugins, and Mini Apps that compound across tasks). Engineered across all three layers, MiniMax Code stands on the Pareto frontier -- matching Claude Code's frontier quality using 57% fewer tokens (less than half the token cost per task), with no harness scoring higher on fewer tokens -- and is open-sourced under the MIT license.
