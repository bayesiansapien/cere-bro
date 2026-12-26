---
source: farmer/huggingface
farmed: 2026-12-26T14:14:23+05:30
arxiv_id: 2612.35130
url: https://huggingface.co/papers/2612.35130
arxiv_url: https://arxiv.org/abs/2612.35130
date: 2026-12-25
---

# MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?

Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA.
  We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks. The standalone tasks cover register-transfer level (RTL) design, gate-level netlist construction, placement, clock tree synthesis, detailed routing and repair of design-rule violations. End-to-end tasks span specification to layout. The MetaEDA Score measures delivery and resource use against fixed references.
  Tools written by GPT-6.3 Astra and DeepSeek-V4.1-Flash-1214 delivered accepted layouts for 15 and seven circuits, respectively. GPT and DeepSeek both delivered RV32IM layouts despite failing to route a fixed implementation of the same specification. Neither used its exported RTL to select gates. On all five circuits with paired commercial results for both agents, commercial tools used less cell area when they started from GPT's gate-level netlist than when they synthesized its RTL.
  These results show that AI agents can develop circuit-specific EDA tools and jointly optimize circuits and their implementation tools to explore design alternatives beyond conventional design flows. Detailed benchmark results and design files are available at https://metaeda-bench.com/.
