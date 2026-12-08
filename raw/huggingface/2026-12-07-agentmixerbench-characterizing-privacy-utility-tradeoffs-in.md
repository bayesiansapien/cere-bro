---
source: farmer/huggingface
farmed: 2026-12-08T05:31:42.044800+00:00
arxiv_id: 2612.06945
url: https://huggingface.co/papers/2612.06945
arxiv_url: https://arxiv.org/abs/2612.06945
date: 2026-12-07
---

# AgentMixerBench: Characterizing Privacy-Utility Tradeoffs in Open-Ended Multi-Agent Ecosystems

AI agents increasingly act on behalf of people and will soon interact with agents acting for others. Two such agents can find opportunities that neither person knew to look for, but only by disclosing private facts before they know which ones are relevant. Previous work on agentic privacy evaluates disclosure in specific tasks known in advance, so it remains unclear how agents trade privacy for utility when the opportunity itself must be discovered in conversation. We introduce AgentMixerBench, a benchmark that simulates a mixer where agents meet on behalf of their users to find opportunities between them. Across 3,509 conversations and 14 models, we first show that different models make different privacy-utility tradeoffs: when users state no privacy preference, some find fewer than half of the opportunities, while others irrelevantly disclose up to 21% of the facts they hold. Surprisingly, newer model releases do not meaningfully improve these tradeoffs, whereas larger models within the same generation do. Second, models are much more responsive to prompts steering them toward privacy than toward utility: the median model cuts 75% of its irrelevant disclosure when its user prefers privacy, but finds only 22% of the opportunities it missed when its user prefers utility. Which models are Pareto-optimal depends on the user's privacy preference: Muse Spark 1.3 is Pareto-optimal under a preference for privacy but not for utility, and GPT-6 Luna the reverse. Finally, multi-agent privacy is relational: in all models tested, an agent discloses more irrelevant facts when its partner's user prefers utility, even if its own user prefers privacy. Our results suggest that privacy-utility tradeoffs will depend less on newer model releases than on the model providers and model sizes that people choose, the privacy preferences they give their agents, and the privacy behavior of the agents they meet.
