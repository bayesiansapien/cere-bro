---
source: farmer/huggingface
farmed: 2026-12-16T10:35:25+05:30
arxiv_id: 2612.17741
url: https://huggingface.co/papers/2612.17741
arxiv_url: https://arxiv.org/abs/2612.17741
date: 2026-12-15
---

# SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions

We introduce SwingState, a capability and safety benchmark for AI forecasting agents. First, it evaluates forecast accuracy against the collective judgment reflected in prediction market prices. Second, it enables human oversight and control by tracing and intervening in agents' forecasting decisions. Seven language models predict 506 races' outcomes in the 2026 U.S. midterm elections over the course of five weeks up to Election Day. SwingState archives each agent's objective, search query, prediction market quotes, and subsequent forecasts. We then replay selected decision points to understand how counterfactual information influences agentic behavior. Polymarket's prices achieve a lower average Brier loss (lower is better) than every agent across the five weeks, even after agents see its prices. Moreover, we learn that agents frequently fail to construct concrete search plans and execute on them--and cannot always calibrate their forecasts with new information. Interestingly, we find that agents prematurely choose to stop researching, hastily arriving at a decision. Yet requiring them to search one more time reduces their Brier loss by 0.92 points. Finally, agents exhibit large heterogeneity: Claude Opus 5.5 forecasts best but searches poorly, and pairing GPT-6 Luna's search with Opus's reading achieved a lower Brier loss than any model working alone on hard races. Although frontier AI agents fall short of collective human intelligence in forecasting electoral behavior, understanding their decisions offers an opportunity to improve them. As such, we release 121,236 forecasts and 23,465 search records at https://www.swingstatebench.com.
