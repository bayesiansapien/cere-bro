# Our Agents Shipped 6,000 PRs. Now They Build Features

**Channel:** AI Engineer
**Published:** 2026-12-15
**Source:** https://www.youtube.com/watch?v=bQp756z71R0

## TL;DR
Alex Lebedev (PostHog) describes "self-driving": background agents that consume about 40 product data sources (errors, session replay, support, analytics), dedupe them into reports, and open mergeable PRs. The durable lessons: benchmark every agent and model, keep human-facing output small, give agents memory, and verify fixes after merge.

## Key Takeaways
- Pipeline: ingest, denoise, safety check, semantic grouping, research "is this worth fixing", then PR or report. Many problems (churn risk) are not code-fixable, so a report is the product. About half of customers want only reports.
- 15 minute batching buffer before generating a PR, so 300 duplicate tickets become one report instead of 300 PRs.
- Scouts: about 90 scheduled agents, each with one narrow skill (Discord feedback, feature flag cleanup, competitor claim checks, CI improvement). They became useful only after adding long-term memory, which is just markdown files in long-lived sandboxes. Cheap pre-check first, spin up a paid sandbox only if there is something to do.
- Meta-scouts audit other scouts. One found secrets leaking in CI logs and a fix merged in about 40 minutes.
- Follow-up checks after merge (e.g. did the failing test stop failing) close the loop. Agents are "a casino", so verifying is cheap and necessary.
- A small ranking network predicts which reports get opened, actioned and fixed. Top-20 open rate is 58% for PostHog's own team versus 20% random.
- Code review: isolated agents for review, validation and implementation. No model reviews its own code, validates its own findings, or writes from findings it validated. Less than 10% of LLM findings are kept. Claims more than 15,000 PRs merged with this, no serious incidents. They dropped Greptile and CodeRabbit for the internal system.
- Scale: about 2 to 2.5 trillion tokens per month. At that scale a 5% model-choice gain is real money.

## Architecture & Optimization Mechanics
- **Benchmarking agents:** define rubrics per scout, run 20 to 30 variants across model and effort, compare. Finding: a high-effort model vs medium was mostly cosmetic for one financial task, and a cheap "flash" model looked good on vibes but failed benchmarks (slow and weak). This is exactly the routing problem: per-task rubric-based model selection beats vibes.
- **Code review benchmark:** 33 past incidents, with the causing PR and fixing PR, scored by how many incidents the reviewer would have prevented.
- **Replay Vision:** a self-trained visual encoder over session replays finds frustrating sessions (rage clicks, silent form failures). Moat: PostHog can use opted-in replays for training.
- **Throttling output** is treated as a core feature, since customers ignore hundreds of reports.
- Safety: they deliberately blocked fully human-free end-to-end PRs via prompt and sandbox limits.

## Grounded Context (Web Enrichment)
PostHog's own posts corroborate the direction. Self-driving PRs were 11% of merged PRs in October and agent-opened PRs in the monorepo reportedly rose from about 20% to 70% in four months. One post cites more than 6,500 PRs merged in October 2026 versus 1,354 a year earlier. PostHog also acknowledges that line-by-line human review is unrealistic and needs review agents. A third-party ZenML write-up describes the same observability-to-PR pipeline.

Discrepancies: the video transcript says "66 PRs" and "66,000 PRs", which is garbled; the title says 6,000. Treat exact counts as unreliable. The talk is also a vendor pitch with no independent quality data (revert rate, bug rate) beyond "no serious accidents". Product naming has shifted (PostHog Code now PostHog Desktop per a launch note).

## Real-World Application / Actionable Step
- Routing work: copy the rubric-plus-trial harness. For each task class, score 20 to 30 (model, effort) combos and pick the cheapest that holds quality. Re-run when models change.
- Add a deterministic post-merge verification step to any eval or agent loop.
- Separate generator, validator and fixer roles across different models or vendors to cut correlated errors.
- Keep agent memory as plain markdown, versioned.
