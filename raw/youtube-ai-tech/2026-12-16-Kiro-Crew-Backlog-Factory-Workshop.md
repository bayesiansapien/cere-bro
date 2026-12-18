# Build Your First Kiro Crew App

**Channel:** AI Engineer
**Published:** 2026-12-16
**Source:** https://www.youtube.com/watch?v=5jxA7FRxFso

## TL;DR
AWS workshop on Kiro Crew, an open-source workspace that bundles agents, memory, skills, timers and approvals. The pitch: chat is the wrong interface for batch work, so Crew "apps" give each workload its own UI (board, queue, pipeline). Hands-on build: a backlog factory that triages GitHub-style issues and drives fixes to ready-to-merge diffs.

## Key Takeaways
- Crew app = agent plugin (skills plus MCP) plus cron jobs, memory, harness API calls and a bundled UI (React/JS front end, Python/JS back end). The analogy is OS, apps, app store.
- Built-in apps: chat, task runner, backlog factory. Apps are shareable via GitHub with a manifest.
- AWS dogfoods it on its own repo: about 195 issues a day, labels move issues through needs-triage, reproduce, fix, review, ready-to-merge.
- Workshop design: reproducer agent (real failing CLI command and output per bug), fixer and reviewer sub-agents in a loop until green, human does final merge. Sub-agents run in parallel but queue under memory pressure.
- Rationale for custom UI over chat: context for older cards gets lost as a chat grows.

## Architecture & Optimization Mechanics
- State lives in the app (board), not in the conversation. This is the key design point: offload long-lived task state out of the context window.
- Role separation: triage, reproduce, fix, review as distinct agents. Evidence (actual command output) attached to each card to cut false positives before a human looks.
- Human-in-the-loop gate is a card action (agree, reject, park), then a re-run re-analyzes the list.
- Auto-merge is possible but off by default.

## Grounded Context (Web Enrichment)
Kiro Crew was open-sourced on Aug 4, 2026 (Apache 2.0, kirodotdev/KiroCrew), reportedly grown from an internal Amazon tool (MeshClaw) used by tens of thousands of developers. It uses ACP and MCP, but at launch runs on the proprietary Kiro CLI, so "open" is partial. At re:Invent AWS added shared crews for teams. The talk claims about 5K GitHub stars, which I could not verify. Workshop was run with free credit codes (1,000 credits) and Wi-Fi problems, so it is a promotional lab, not a benchmark. No quality or cost data on the factory was given.

## Real-World Application / Actionable Step
- Borrow the pattern, not the product: keep issue and eval state in an external board or file, not in agent chat history.
- For Amit's benchmarks and routing evals, a card-per-case view with attached raw evidence would make failure triage faster than chat logs.
- Low priority to adopt Kiro Crew itself given CLI dependency.
