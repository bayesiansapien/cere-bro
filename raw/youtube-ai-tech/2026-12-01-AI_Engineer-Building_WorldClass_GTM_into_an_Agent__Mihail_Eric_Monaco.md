# Building World-Class GTM into an Agent (Mihail Eric, Monaco)

**Channel:** AI Engineer
**Published:** 2026-12-01
**Source:** https://www.youtube.com/watch?v=TI9MiZJnFSg

## TL;DR
Monaco's head of AI lays out a generic vertical-AI agent stack with sales expertise layered on top. The stack has five pieces:
- A proprietary world model (**~30M companies, ~500M people**) plus customer meeting and email exhaust.
- A micro-VM sandbox.
- A custom MCP.
- A memory system that self-updates through **"reflections"**.
- Expert-defined evals across **100+ agent tasks**.

The thesis is that software is commoditizing, so go-to-market expertise and vertical workflows are the remaining alpha. The headline numbers are **30%+ reply rates** for re-engaging ghosted leads (claimed ~10x average) and **5.8%** for a "lookalike" agent vs **2 to 3%** for cold outbound. They are vendor-reported, unaudited, and partly apples-to-oranges. The useful part is the architecture, especially the reflection-to-memory promotion loop and the claim that "correctness is contextual" to subject-matter experts. The rest is a pitch.

## Key Takeaways
- **What makes go-to-market world-class, by the talk's definition:**
  - Knowledge: which companies, which people, what they value.
  - Judgment: who to contact, the angle, and when.
  - Procedure: building the TAM from the ICP, sequences that convert.
  - Adaptivity: changing course as the org and the buyer evolve.
- **The vertical stack, bottom to top:**
  1. World model and data access.
  2. Workspace: short-lived file systems on micro-VMs, plus long-term persistence of agent work.
  3. Memory.
  4. Expert-defined workflows.
  5. Evals running through every layer.

  The speaker admits it is generic ("could have been a talk about insurance"). The moat is the domain nuance layered on top.
- **The data moat is the exhaust, not the static records.** Static company and person data can be bought from vendors. The differentiator is per-customer data: **thousands of transcribed sales meetings and up to hundreds of thousands of emails per org**, continuously re-enriched so each customer's sales motion is always current.
- **Custom MCP** over the world model, plus dynamic third-party connectors for bespoke customer tools.
- **Memory with reflections:**
  - Memory is seeded at onboarding: user-level emails and preferences, org-level ICP and business context.
  - Event triggers (meeting converted, deal closed) start agents that read the surrounding context.
  - Those agents write **candidate reflections** to a store.
  - Candidates are periodically **ranked and promoted** into shared memory.
- **Two workflow modes:**
  - Opinionated first-party "Monaco agents" (meeting prep, coaching, pipeline review, demand gen) tuned to their harness. They claim these are cheaper and faster than running the same workflow in a general agent.
  - A bring-your-own **agent builder** for vertical-specific motions, such as warm-intro discovery or call-transcript scoring with Slack coaching.
- **Evals:**
  - "Traces are the new oil." They use Braintrust and Judgment Labs.
  - Ground truth is defined by in-house sales experts. There is no absolute correctness in vertical AI.
- **Org design:**
  - The head of agent deployment is their **best salesperson**, not an engineer or product manager.
  - Salespeople get an **equal vote** on what gets built.
  - The go-to-market team uses the same MCP as the agents, so there is no distribution shift.
  - A shared Slack bot doubles as SRE and customer success manager.
  - Traces are visible to non-engineers, and cross-functional agent hackathons are routine.
- **Results claimed:**
  - Re-engagement agent: **30%+** reply rate on warm-gone-cold leads.
  - Lookalike agent, prospecting from a closed-won account: **5.8%** vs 2 to 3% cold.
  - Anecdotally, a **$15M** deal sourced by the lookalike agent.

## Architecture & Optimization Mechanics
- **Reflections are memory consolidation with a promotion gate.** It works like a write-back cache: events produce candidates, a ranker filters them, and the survivors are committed to global memory. The ranker is the critical, undisclosed component. Without it, memory bloats and contradicts itself, which is the same collision problem as overlapping MCP connectors.
- **Harness specialization as a cost lever.** The claim that first-party agents are cheaper than running in a general agent is a form of **workflow-level distillation**. Domain procedures are hard-coded into tools and prompts, so the model spends fewer reasoning tokens rediscovering the procedure. This is the same economics as routing easy queries to small models: move fixed structure out of the model.
- **Evaluation design:** 100+ task-specific evals with expert-defined rubrics is the right pattern. But reply rate is a lagging, confounded metric. Lead warmth, deliverability, and multi-channel touches all move it. The talk gives no offline-to-online correlation between eval scores and reply rate.

## Grounded Context (Web Enrichment)
**Company context:** Monaco was founded by **Sam Blond** (ex-Brex head of sales, ex-Founders Fund partner) and Brian Blond. It came out of stealth in **February 2026** with **$35M** (seed plus Series A, led by Founders Fund) and raised a **$50M Series B led by Benchmark in May 2026**, for **$85M+** total. It is positioned against Salesforce and HubSpot, and as of mid-2026 coverage was still in public beta with hundreds of customers. The "two and a half years" timeline in the talk includes the stealth period.

**Fact-check on reply rates: the comparisons are partly misleading.** 2026 benchmarks put average B2B cold email replies at roughly **3.4%** (Instantly), with **3 to 6%** called healthy (Apollo). Belkins' strict net-new measure is as low as **0.45%**. Top-quartile campaigns reach **~5.5%**. So 5.8% for lookalike outbound is good but not exceptional. It is near top-quartile, not a step change, and "2 to 3% best case for cold" understates the benchmark. The **30%+ re-engagement** figure compares warm, previously engaged leads to a cold baseline, so "10x" is apples-to-oranges. An audience member from a YC startup using Monaco said directly that their rates were nowhere near this. The speaker answered that it depends on a multi-channel approach (calls, LinkedIn, gifting). Treat the numbers as best-case customer anecdotes. On memory, the reflection pattern matches the industry direction: Letta and Berkeley's "sleep-time compute", and Anthropic's 2026 "dreaming" memory consolidation for Claude agents. Critics warn the same promotion path can entrench bad habits or biased task subsets. That is exactly why Monaco's undisclosed ranking step matters.

## Real-World Application / Actionable Step
- **Low direct relevance to compression or routing.** Two transferable ideas:
  - **Promotion-gated memory as a router knowledge base.** For a routing system, log outcome events (query routed to a small model then escalated, user regenerated, judge failed). Generate candidate "routing reflections", meaning query patterns that the small model fails on. Promote them into the router's features or few-shot set only after they pass a ranker or eval threshold. This is an online-learning loop for routers without retraining.
  - **Workflow distillation before model distillation.** Before compressing a model for an agent, check how many tokens the agent spends rediscovering fixed procedure. Encoding it into tools often cuts cost more than quantization, and the two compound.
- **If evaluating sales-AI vendors** (for a startup or investment angle), demand reply rates broken out by lead warmth and channel, and compare against the 3 to 5.5% benchmark band, not "2 to 3% cold".

Sources: [TechCrunch: Sam Blond launches Monaco](https://techcrunch.com/2026/02/11/former-founders-fund-vc-sam-blond-launches-ai-sales-startup-to-upend-salesforce/), [Built In: Monaco raises $50M Series B](https://builtin.com/articles/monaco-raises-50m-series-b-20260518), [Dealroom: $35M with humans in the loop](https://dealroom.co/news/125754-monaco-raises-35m-for-ai-sales-platform-with-humans-in-the-loop/), [Instantly: email sequence benchmarks 2026](https://instantly.ai/blog/email-sequence-benchmarks-2026-whats-a-good-open-rate-reply-rate-and-cost-per-meeting/?lng=en), [Apollo: reply rate benchmarks](https://www.apollo.io/insights/what-is-a-good-benchmark-for-reply-rates-in-cold-outreach), [Belkins: 2026 cold email response rates](https://belkins.io/blog/cold-email-response-rates), [Mailshake: cold email benchmarks 2026](https://mailshake.com/blog/cold-email-benchmarks-2026/), [Anthropic: components of agent memory](https://anthropic.com/engineering/components-of-agent-memory), [The New Stack: Anthropic agent memory dreaming](https://thenewstack.io/anthropic-agent-memory-dreaming/), [Ken Huang: why AI agents are starting to dream](https://kenhuangus.substack.com/p/why-ai-agents-are-starting-to-dream)
