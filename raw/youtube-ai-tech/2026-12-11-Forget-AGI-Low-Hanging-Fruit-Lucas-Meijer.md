# Forget AGI. You're Surrounded by Low-Hanging Fruit (Lucas Meijer)

**Channel:** AI Engineer
**Published:** 2026-12-11
**Source:** https://www.youtube.com/watch?v=-ZQHi-OiED0

## TL;DR
Coding-agent output quality comes from cheap process discipline, not exotic architectures. Meijer's recipe: a static self-review follow-up prompt after every task, diff-stat sanity checks, fresh-context review with proof-of-reachability for each finding, terse "decision" style planning, and making the agent set up the evaluation environment for you. When an agent errs, fix the system around it (design catalog, better verification), not just the prompt.

## Key Takeaways
- Never one-shot. Fire the same follow-up after every task: review all work, find missed simplifications, reuse shared code, delete dead code, remove leftovers from earlier attempts, list shortcuts taken.
- Diff stats are a cheap anomaly detector. Split plus/minus into production vs test code. +800 in tests is fine, +800 in implementation for a small ask is a red flag.
- Review in an empty context, not the same agent. Agents asked to find problems will invent them, so require every finding to ship with a reproducible proof (integration test or Playwright script). Slow and token-heavy, but it kills fictional edge-case churn.
- "Adversarial review" is vague. Meijer prefers a new context over a different vendor or a mean prompt. No one he polled has a review workflow they like.
- Planning without the wall of markdown ("L plan", a riff on Matt Pocock's grill-me skill): the agent states its recommended answer as a decision, ordered big to small, with rationale and alternatives folded away. Reply "3B" to mean accept 1 and 2, swap 3 for alternative 3B, assume 4+ unread. The agent echoes its interpretation each round.
- Make the agent do the legwork of evaluation: it should open the browser at the right lesson, or use tmux send-keys to drive a TUI into the changed screen, so the human only judges the result. Optimize for operator attention, like the simul chess rule.
- On a miss, the real option is to open the machine: update AGENTS.md, improve CLI help, restrict freedom (a design catalog the agent must reuse), or improve verification (iOS simulator tooling for Linux cloud agents).
- Rule of thumb for skills: if you re-explain something a second or third time, encode it somewhere (comment, AGENTS.md, skill). Read others' skills and adapt, do not paste libraries wholesale.

## Architecture & Optimization Mechanics
- Failure mode is context-trajectory lock-in. The author agent defends its path, so a fresh-context reviewer is a cheap decorrelation trick. Model-vendor diversity is a costlier variant of the same idea.
- Proof-carrying findings are a precision filter. They trade tokens for a low false-positive rate, which is the same trade as a verifier in a generate-and-test loop.
- Diff-stat priors act as a learned cost model for "how big should this change be", an inexpensive guard against over-engineering that is cheap to automate in CI (flag implementation delta over a threshold).

## Grounded Context (Web Enrichment)
The talk is practitioner opinion, not benchmarked. It lines up with this week's other AI Engineer talks (Factory's risk judge reads policy from mainline, Composio's one-surface-per-agent rule): independent verification and bounded scope keep recurring. Kambhampati's NEMO talk (separate page) gives the theory: verifiers outside the generator are what make agent loops reliable. Treat the "no good review workflow exists" claim as an honest data point from a small Twitter poll, not a survey.

## Real-World Application / Actionable Step
- Add the static self-review prompt as a post-task hook in your agent harness for inference-stack work (vLLM patches, quantization kernels).
- Add a CI check that prints production vs test diff stats and flags implementation-heavy changes.
- For kernel or quant-accuracy PRs, require reviewer findings to include a failing micro-benchmark or perplexity regression script as the "proof".
