# Warning: This Pull Request Contains Graphic Content

**Channel:** AI Engineer
**Published:** 2026-12-15
**Source:** https://www.youtube.com/watch?v=8DEN90VhnRo

## TL;DR
Stephen Chin and Cassandra Chin present TraceTune, an open-source tool that writes accurate PR descriptions from agent traces. They announce Relate, an embedded Rust graph database, which builds a compact deterministic evidence brief. Result: slightly better quality and 31 to 41% lower PR cost.

## Key Takeaways
- AI-written PRs overstate and misorder facts (claiming tests passed that ran before the last change, or in parallel). A review loop is required even with top models.
- TraceTune reads raw Claude/Codex logs rather than the agent's compressed context, which hallucinates after repeated compaction.
- Pipeline: scope traces to branch, research, draft, review, revise, loop.
- Cheap models (Haiku class) write poorly (bullet-heavy, procedural), but can review well given a good brief.
- Reported PR cost reduction: about 31% on Claude, with 38% and 41% also quoted for Codex (the transcript is ambiguous on which figure applies to which). Quality lead: +2 points (Claude), +4.4 (Codex) on a 100-point scale, across 20 PRs, multiple judges.

## Architecture & Optimization Mechanics
- **Evidence graph:** nodes for recorded runs, edits, requests, rationale, checks. Neighborhood expansion and Louvain community detection gather related facts (code, the reason, the checks) into a small brief.
- **Deterministic front end:** log collection, brief construction and dump are plain in-memory code, no LLM tokens or latency.
- **Model tiering:** capable (Sonnet-class) writer, cheap (Haiku-class) reviewers running in parallel on separate axes (accuracy, completeness).
- Insight: spend structure to buy down model size. Better retrieval and context shaping let the small model do the checking.
- Development cost was high: about five Max accounts for a couple of weeks, 20 parallel subagents.

## Grounded Context (Web Enrichment)
Relate is real: Neo4j released it as an open-source (reported Apache-2.0) embedded graph database in Rust, queried with Cypher, with Python, Node, WASM, Go, Java, Swift and C bindings and MCP access. I could not find any source for TraceTune or Cassandra Chin, so the benchmark numbers are unverified and self-reported. The sample is 20 PRs, a 2 to 4 point quality delta on a 100-point LLM-judged scale is likely within noise, and the judges are LLMs. The cost drop is the more credible result, since it follows from the tiering. The talk gave Relate a next-day launch, and Neo4j's release posts are consistent with that. Relate is a Neo4j project, not part of TraceTune.

## Real-World Application / Actionable Step
- For routing work: this is a clean worked example of "big writer, small parallel verifiers with a structured brief". Test it in router eval: strong model for generation, small models for narrow rubric checks.
- Build verification inputs from raw traces plus deterministic extraction instead of letting an agent summarize its own history.
- Skim Relate's README for lightweight in-process graph retrieval for agent memory.
