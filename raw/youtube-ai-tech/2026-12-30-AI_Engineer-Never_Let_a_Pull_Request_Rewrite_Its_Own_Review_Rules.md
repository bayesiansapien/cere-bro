# Never Let a Pull Request Rewrite Its Own Review Rules

**Channel:** AI Engineer
**Published:** 2026-12-30
**Source:** https://www.youtube.com/watch?v=v8-AMSrHFc4

## TL;DR
Auto-merge for agent code needs a platform-level barrier. A "risk judge" reads its policy from the mainline branch, so a PR cannot change the rules it is judged by.

## Key Takeaways
- Every PR gets code review, security review, QA and a live preview before the judge runs.
- The judge sees the exact diff and a checkout it can build and test.
- It runs only after all review threads are resolved.
- A weekly job mines review comments, keeps the ones authors acted on, and turns them into review guidelines.

## Architecture & Optimization Mechanics
- **Trust boundary:** policy from main, evidence from the PR head.
- **Feedback loop:** "was the comment acted on" is a cheap implicit label for review quality.
- **Gap:** reading policy from main does not protect the judge's runtime if it executes PR code.

## Grounded Context (Web Enrichment)
The speaker's "Adroid" is most likely a Droid from Factory AI (the transcript is garbled). Factory's public [droid-action repo](https://github.com/Factory-AI/droid-action/pull/324) shows PR auto-approval with policy in a `.factory/review.yaml` file. A [release PR](https://github.com/Factory-AI/droid-action/pull/406) flags an open concern that the judge runs PR code under the same OS user as the credentials reporting its verdict, so a PR could alter the verdict. I could not confirm the read-from-main rule in documentation.

## Real-World Application / Actionable Step
- Apply the same rule to routing and compression pipelines: load eval sets, quality thresholds and router policy from main, never from the change under test.
- Run untrusted code in a sandbox with no access to the verdict credentials.
- Use accept/override signals as weekly labels to retrain your router or judge.
