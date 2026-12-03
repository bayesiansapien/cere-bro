# Scaling Enterprise AI: Platform Challenges Beyond MCP (Utkarsh Shrivastava, Netflix)

**Channel:** AI Engineer
**Published:** 2026-11-30
**Source:** https://www.youtube.com/watch?v=CPFzXqnxIfk

## TL;DR
Netflix rolled an internal agentic suite out to **10,000+ employees** and learned that MCP solves *connection*, not *disagreement*. Once many connectors can answer the same question, the agent silently picks one source and returns **one confident answer**. That answer can be correct and still not what the user meant. The flagship example: "how many watched Rousey vs Carano?" returned **12.4M** from the analytics connector and **~17M** from a later transactional connector. Both were right, one being the card average and the other the fight peak. The fix is organizational plus eval-driven: three "judges" (owners via CI evals, evidence via labeling both answers, intuition via who is asking) and a platform that owns routing accuracy. It is a solid practitioner talk. The ideas are sound but not novel, and there are no numbers on routing accuracy before or after.

## Key Takeaways
- **The tool is the tip of the iceberg.** Frontier vendor suites change weekly, so the harness is swappable. The durable investment is enterprise skills, MCPs, and human-in-the-loop design.
- **Every connector you add is another way to choose wrong.** There are three collision types:
  1. **Same word, different meaning:** "watched" can mean the card average or the fight peak. Only the business can define it, and no LLM can resolve it.
  2. **Overlapping scope:** two tools truthfully claim the data.
  3. **No owner:** MCP made exposure cheap but never settled who is authoritative.
- **Trust erodes fast.** Early wrong-but-plausible answers caused escalations at Netflix.
- **RBAC is step zero, not the destination.** Gate connectors by domain at the platform entry point (marketing sees marketing MCPs), then relax gradually. It hides collisions rather than solving them.
- **Judge 1, Owners (eval + CI):**
  - Start with **20 to 50 cases** mined from real failures.
  - Run the full regression on every skill, plugin, or connector commit.
  - Run it against **every model offered**, because a suite passing on one model can fail on another.
  - A failure emails the data-owning team, which is often the first time it learns another team claims the same entity.
- **Judge 2, Evidence:** do not let recency bias (newest connector wins) or tenure bias (oldest connector wins) decide. When sources conflict, **label both** (average and peak). This is a fallback, not a rule.
- **Judge 3, Intuition:** the role of the asker disambiguates. An on-call engineer wants peak load, while a business planner wants the average. Interactive agents should ask. Long-running agents should **pick one, state the assumption, and continue**.
- **Blast radius scales with the action:**
  - Reads are cheap to get wrong.
  - Reversible writes (a dashboard update) need strong observability and rollback.
  - Irreversible writes (a company-wide email, earnings-deck numbers) need the strongest gates.
- **Routing order flipped in production.** Netflix first queried analytics and fell back to transactional, then reversed it. Transactional has answers to everything, while analytics only gets business-relevant rollups. Transactional now routes first and hands off to analytics.
- **Unsolved:**
  - Authoritative ownership of shared entities (e.g., finance-relevant talent data).
  - Retiring connectors, since there is no teardown discipline yet.
  - When sharing is worth its coordination cost.

## Architecture & Optimization Mechanics
- **This is a routing problem with ambiguous labels.** The tool router is a classifier over connectors whose classes overlap, and the ground truth depends on a latent variable (user intent and role). A single argmax produces a confident wrong answer. The right output is a distribution, or a set-valued answer when the top-2 are close. That is exactly the "label both" judge.
- **Success metrics are routing metrics:**
  - Routing accuracy on a fixed benchmark, rerun on every change.
  - Fewer fallbacks and retries.
  - Fewer hard conflicts, meaning a new connector should not steal queries owned by an existing one.

  The last one is a **regression test on routing decision boundaries**, the agent analogue of checking that a pruned or quantized model did not shift its decisions on a golden set.
- **Cross-model regression is the key operational insight.** Swapping the model behind a fixed tool set changes routing. Any model substitution (cheaper tier, quantized variant, new release) needs a tool-selection eval, not just a task-quality eval.
- **Role as a routing feature.** Conditioning the router on user role and team is a cheap, high-signal feature that most MCP gateways ignore.

## Grounded Context (Web Enrichment)
**The example checks out exactly.** Netflix's own release reports Rousey vs Carano (MVP MMA, **May 16, 2026**) averaged **12.4M** global Live+1 viewers across the triple main event. It **peaked at nearly 17M**, with US figures of 9.3M average and 11.6M peak. One correction: the speaker says May 19th, which was the day the numbers were announced, not the fight date. The **10,000-employee** scale is unverified. Public sources describe Claude-based agent tooling for **3,000+ developers**, plus job postings for an internal **MCP Gateway**, Model Gateway, and Agent SDK. A company-wide non-engineering rollout to roughly 10k (Netflix has roughly 14k+ staff) is plausible but not independently documented.

The core claim, that more tools means worse selection, is well supported. **RAG-MCP (2025)** found correct-tool selection at **13.62%** with all tool definitions in context, rising to **43.13%** when a retriever shortlisted tools first. It also names overlapping functionality as a cause. 2026 work (semantic tool discovery, MCP-scale datasets measuring top-1 accuracy from 10 to 100 tools) confirms the trend, and Anthropic's Tool Search reportedly lifted selection accuracy similarly. What the talk adds is the *semantic* layer: even perfect tool retrieval fails when two tools are both correct for different meanings. Verdict: correct and useful, but light on numbers. There is no reported routing accuracy, conflict rate, or before/after trust metric.

## Real-World Application / Actionable Step
- **Treat tool and connector routing like model routing.** Keep a golden set of ambiguous queries with acceptable answer *sets*, not single labels. Score set-coverage and calibrated abstention, not just top-1.
- **Add a "collision test" to any router you ship.** When a new route (model, tool, expert) is added, measure how many golden queries it steals from existing routes. This is directly reusable for LLM-router work: adding a new cheap model to the pool should not silently capture queries the stronger model owned.
- **Gate model swaps on tool-selection evals.** Before replacing a frontier model with a distilled or quantized one in an agent, rerun tool-selection accuracy, not only end-task quality. Compression often degrades instruction following and tool-call formatting before headline benchmarks move.
- **Use role and context as cheap router features.** Pass role or team metadata into the routing decision. It is free signal that reduces ambiguity without extra model calls.

Sources: [Netflix: Rousey vs Carano peaks near 17M, averages 12.4M](https://about.netflix.com/en/news/netflix-viewership-peaks-with-nearly-17-million-global-viewers-for-mvp-mmas-rousey-vs-carano-averaging-12-4-million-viewers-across-the-triple-main-event), [Variety: 12.4M average](https://au.variety.com/2026/tv/news/ronda-rousey-gina-carano-12-4-million-viewers-netflix-36781/), [Fox Sports: US-record MMA viewership](https://www.foxsports.com/articles/ufc/rouseys-return-draws-usrecord-mma-viewership-for-netflix), [Awful Announcing: measurement caveats](https://awfulannouncing.com/netflix/claims-12-million-global-viewers-ronda-rousey-fight.html), [RAG-MCP (arXiv)](https://arxiv.org/html/2505.03275v1), [Semantic tool discovery (arXiv)](https://arxiv.org/html/2603.20313v1), [MCP tool-scale dataset (arXiv)](https://arxiv.org/pdf/2602.23367v1), [HackerNoon: agents pick the wrong tool as tools grow](https://hackernoon.com/ai-agents-pick-the-wrong-tool-more-often-as-you-add-tools-and-research-shows-why), [Anthropic webinar: scaling agent development at Netflix](https://www.anthropic.com/webinars/scaling-ai-agent-development-at-netflix), [TechDogs: Netflix 3,000+ developers](https://www.techdogs.com/tech-news/td-newsdesk/netflix-taps-claude-sonnet-45-to-scale-ai-agent-development-across-3000-developers), [Netflix job: Agent Platform / MCP Gateway](https://www.workingnomads.com/jobs/software-engineer-5-agent-platform-ai-platform-netflix)
