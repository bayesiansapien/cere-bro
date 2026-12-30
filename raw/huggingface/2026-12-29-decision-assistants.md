---
source: farmer/huggingface
farmed: 2026-12-31T01:14:01+05:30
arxiv_id: 2612.37771
url: https://huggingface.co/papers/2612.37771
arxiv_url: https://arxiv.org/abs/2612.37771
date: 2026-12-29
---

# Decision Assistants

As execution gets faster with AI agents, we are increasingly bottlenecked by our ability to decide what to do. Superintelligence should help us make better decisions. We take a step towards this vision by training language models to predict the consequences of any action in free-form natural language. Users can then decide which action to take based on their preferences. We curate personal, public, and scientific decision instances from the web, as for decisions taken in the real-world, we can eventually know their outcomes. We ask models open-ended questions about the consequences of actions, which makes the predictions long-form, and not formally verifiable. We solve this challenge by measuring reader outcomes: a reader model uses the long-form prediction to answer relevant verifiable forecasting questions. This grounds the evaluation in real-world outcomes, creating a scalable supervision signal. Using Reader Outcome Rewards (ROR), we post-train models up to 594B parameters, leading to large improvements in their ability to predict consequences, beating Claude Opus 5.5 and Gemini 4 Neon at sim50times lower cost. The trained model's outputs better anticipate important consequences, and faithfully express verbalized uncertainty, becoming both, more informative for readers, and shorter. We hope our work helps build language models that improve human decision making.
