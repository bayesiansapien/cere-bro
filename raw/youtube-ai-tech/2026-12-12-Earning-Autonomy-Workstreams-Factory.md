# Earning Autonomy: From Missions to Workstreams (Luke Alvoeiro, Factory)

**Channel:** AI Engineer
**Published:** 2026-12-12
**Source:** https://www.youtube.com/watch?v=PEkRWqhBbl4

## TL;DR
Factory moved from "Missions" (plan everything up front, run for days) to "Workstreams": standing goals with an orchestrator, shared memory, per-workstream sandboxes, and a graded autonomy dial (L1 to L4). Trust is earned checkpoint by checkpoint, measured by a "regret-free merge rate".

## Key Takeaways
- Missions failed on three axes: no mid-run interaction, cost blowup (adversarial review at each milestone grew a mission from about 60 to over 200 features), and context locked to one person.
- OS analogy: scheduling, safe concurrency, shared state. Work needed an OS, not a DAG. Rigid agent DAGs were too expensive and did not generalize.
- Harness efficiency compounds over thousands of turns. Biggest lever: programmatic tool calling (code mode). Moving 150 Linear tickets: about 30 inference calls and 1M tokens normally vs one generated program and about 60k tokens.
- Environments: reusable sandbox definitions (repos, tools, deps), orchestrated by one control plane, runnable in the customer's VPC (EC2, Kubernetes).
- Workstream = goal + identity + environment + memory. Runs as you, can move to a service account. Orchestrator prompt is short: delegate first, give each agent an area of ownership.
- Autonomy levels: L1 pauses at spec, PR, and merge. L4 auto-merges. Raise the level only after observed accuracy.
- Platform-level gate: code review, security review, QA, live preview, then a risk judge that reads policy from mainline so a PR cannot rewrite its own rules.
- Self-measurement: regret-free merge rate (merged, never reverted or hot-fixed), compared for droid vs human PRs. Bar for L4 is beating humans, like self-driving cars. Claimed one October week: about 800 PRs to dev, 99% written by Droid, all reviewed by it.

## Architecture & Optimization Mechanics
- Code mode shifts orchestration out of the inference loop: fewer round trips, smaller context, fewer prompt-cache misses. Highest-ROI harness change described.
- Harness tuned per model to even out "jaggedness" as new models land every few weeks, which is a routing and adapter problem in disguise.
- Weekly mining of review comments that authors acted on, plus daily revert analysis, feeds guidelines back into the loop.

## Grounded Context (Web Enrichment)
Factory's docs confirm Missions as a multi-model (orchestrator, worker, validator) system and support for self-hosted models via vLLM. I could not independently verify the 800-PR, 99% claim or the regret-free merge numbers. They are vendor self-reports, and "regret-free" omits bugs that never trigger a revert. The self-driving analogy is rhetoric: human PR baselines are noisy and selection-biased.

## Real-World Application / Actionable Step
- If you build agent tooling, copy code mode: have the model emit one script for bulk tool work.
- Track revert and hot-fix rate for agent-authored vs human changes before expanding autonomy.
- Same dial applies to routing: start the router at "human reviews all fallbacks" and loosen as measured quality holds.
