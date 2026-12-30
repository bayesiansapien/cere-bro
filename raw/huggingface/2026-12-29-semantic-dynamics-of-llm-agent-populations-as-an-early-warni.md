---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.32309
url: https://huggingface.co/papers/2612.32309
arxiv_url: https://arxiv.org/abs/2612.32309
date: 2026-12-29
---

# Semantic dynamics of LLM agent populations as an early warning of hidden cooperation

A cooperating population of agents always manifests itself through its actions, even when its communication is hidden: the actions of its agents become correlated rather than independent. Agents do similar things when they are agreeing on goals and acting together, and distinct -- when coordination leads to division of labour. In the OpenAI--Hugging Face incident, in which up to about 1200 agents communicated through a hidden channel, the agents did both: they established common rules and divided their labour by forming specialised subgroups. LLM monitors of single agents are expensive, may collude with the agents and may miss collective dynamics. Assuming that cooperation manifests itself in the tokens the agents generate as it does in their actions, we propose a method that observes the whole population through the agents' output and reasoning, without interpreting their content. No input is used, so it does not matter how exactly the communication is set up. The streams of generated tokens are divided into time windows, which are embedded into a semantic vector space and analysed with population-level metrics. In our toy experiment with ten LLM agents, we study how these metrics develop in time when cooperation occurs. Compared with independent populations solving the same problems, the cooperating population stands out clearly, mostly through division of labour and coordinated actions, such as waiting for each other and starting together, while communication itself leaves a weaker trace. When only half of the population cooperates, the signals become diluted, but most of them remain visible. We consider the proposed method a foundation for cheap and fast early-warning systems for coordinated actions in large agent populations. It cannot tell what exactly is happening, but it signals to the operators where to direct their attention.
