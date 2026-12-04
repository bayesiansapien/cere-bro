# Should This Merge? (Itamar Friedman, Qodo)

**Channel:** AI Engineer
**Published:** 2026-12-04
**Source:** https://www.youtube.com/watch?v=u97zh6Rx8to

## TL;DR
AI code generation has moved the bottleneck to PR review, and finding-level AI review still leaves humans in the loop for every merge. Qodo CEO Itamar Friedman proposes "merge risk" as the signal that lets a system decide when to auto-approve, when to request a human, and when to block. Merge risk should be decomposed into three orthogonal axes (blast radius, behavioral complexity, potential damage), explained in one sentence each, re-estimated after mitigation, and mapped to three policy lanes. It is a clean framework and matches what Qodo shipped in November 2026, but the talk gives no accuracy data on how well an AI estimates these axes.

## Key Takeaways
- **Findings ≠ merge decision.** Findings say what is wrong. Automation needs to know what can go wrong: reversibility, failure modes, recoverability, severity.
- **Three orthogonal axes:**
  - **Blast radius:** reach. Which components and user stories are implicitly affected.
  - **Behavioral complexity:** not size. Small concurrency, ordering or algorithm changes are hard for both humans and AI.
  - **Potential damage:** business criticality, including one-way vs two-way doors (DB migrations are the canonical one-way door). Friedman rates this the most important axis.
- **Output format:** overall risk plus a one-line justification per axis, a link to supporting evidence, and an agent prompt for reducing the risk from medium to low.
- **Risk as an iterative unit.** Run it independently of the findings review, mitigate, re-score. Same spec at lower risk is the goal.
- **Three lanes:** low risk auto-approves (even **30%** of PRs in this lane boosts throughput a lot), medium gets a human reviewer, high also gets spec and plan review.
- **Rules:** unknown counts as high risk. Score the work package, not just the PR, since multi-repo changes land as sets. Merge risk is necessary but not sufficient; unresolved findings and security checks still gate approval.
- **Do not let the authoring agent score its own risk** in the same session. Compliance bias and harness bias inflate approval.

## Architecture & Optimization Mechanics
This is a routing problem in disguise. A PR is a query; the "models" are auto-approve, human reviewer, and senior plus spec review, with very different costs. The three-axis decomposition is the feature vector, and "unknown means high" is a conservative fallback, like routing to the strongest model under uncertainty. The independent-evaluator rule mirrors the LLM-as-judge literature on self-preference bias.

## Grounded Context (Web Enrichment)
Qodo launched **Auto Approval Workflows (Beta)** and **Agent Session Review (Research Preview)** in November 2026. Teams set criteria such as finding severity, blast-radius limits and rule compliance, and add guards that exclude paths like `auth/**`, specific repos or bot authors. Approval is withdrawn if a new commit stops qualifying. CodeRabbit offers a similar "merge low-risk PRs" triage, and Vercel reports **58%** of PRs in its largest monorepo now merge without human review. So the three-lane model is quickly becoming industry standard rather than a Qodo-only idea.

The gap is calibration. No public data shows how accurately Qodo's risk scores predict post-merge incidents or reverts. Without that, "low risk" is a model opinion. Any team adopting this should backtest against its own revert and incident history.

## Real-World Application / Actionable Step
- **Apply the three axes to your own agent PRs** in compression and serving repos. Kernel changes and quantization configs are low-size, high-behavioral-complexity changes. Do not let line count drive review effort.
- **Backtest before auto-approving:** label the last 6 months of PRs with the three axes using a separate model, correlate with reverts and incidents, and only open the green lane where precision is high.
- **Reuse the framing for LLM routing research:** decomposed, explainable risk features beat a single scalar score for escalation decisions, and "unknown escalates" is a sane default for router abstention.
