# Hands-on Gitar: An AI Code Verification Agent for Your CI

**Channel:** AI Engineer
**Published:** 2026-12-16
**Source:** https://www.youtube.com/watch?v=d9EXwn1Eshs

## TL;DR
Sonar's Taylor Luttrell-Williams walks through Gitar, an AI PR reviewer that also diagnoses CI failures and pushes validated fixes. Three-PR lab: out-of-box review, repo-specific context and rules, and CI failure auto-fix with auto-merge. Vendor demo, no benchmarks.

## Key Takeaways
- Problem: agents generate code faster than humans review, so queues and incidents grow.
- Claims: high signal-to-noise (each false positive wastes tokens and risks bad changes), separates real CI breakage from flaky or infra noise, iterates until CI is green.
- Demo 1: reviewer caught an intent bug. A ticket transfer feature let a seller cancel and refund after transferring. Fix via comment "gitar fix".
- Demo 2: `.gitar/review` markdown (all-in pricing policy) plus a rule that posts a "price display check" table whenever pricing changes. Business rules that live in people's heads or Confluence become review inputs.
- Demo 3: a refactor dropped a checked-in guard, so a QR ticket scanned twice returned 200, not 409. Gitar diagnosed from CI logs. Commands "auto apply on" and "auto merge on" plus GitHub rulesets (required checks) gave a fully automated fix and merge.
- Extras: Jira/Linear/Slack functional validation, a "knowledge" feature that learns conventions and false positives weighted by reviewer seniority, cross-repo and cross-PR breakage analysis, agentic security (via an OpenAI partnership).

## Architecture & Optimization Mechanics
- Context inputs: PR diff, comments, description, CI logs per stage, org instructions, rules (condition to action).
- Fix loop is gated by CI plus branch protection, so tests are the oracle.
- Weakness shown live: the first review took minutes, and the presenter switched to a pre-run example. Latency matters in a CI gate.
- Sonar's own caveat: use alongside deterministic static analysis, not instead of it.

## Grounded Context (Web Enrichment)
Sonar acquired Gitar on May 21, 2026 (terms undisclosed) and keeps it as a standalone product while integrating with SonarQube. That matters for reading the talk: it is a first-party sales workshop. No independent precision/recall or fix-rate numbers were presented. "Agentic security powered by OpenAI Daybreak" is a vendor claim I did not verify. The tests-as-oracle autofix pattern is reasonable, but a green CI only proves what the tests cover, as demo 3 shows (the bug was only caught because a test existed).

## Real-World Application / Actionable Step
- Steal the idea: write business-intent documents as review context and attach path-triggered rules. Cheap and model-agnostic.
- Auto-merge only where tests are strong. Keep a human gate on anything the tests do not cover.
- For model routing: reviewers are an obvious tiering target (cheap model screens, strong model verifies). Compare with PostHog's isolated review/validate/fix split in [[2026-12-15-PostHog-Self-Driving-Agents]].
