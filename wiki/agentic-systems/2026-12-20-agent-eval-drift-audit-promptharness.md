# Three checks on self-improving agents: drift, broken tests, prompt bloat

**TL;DR:** Agents that improve themselves miss silent platform changes, frontier models cannot yet reliably spot unfair tests, and a guarded coding agent can stand in for a specialised prompt optimizer.

## Claims
- [RSI-Drift](https://arxiv.org/abs/2612.21771): 165 multi-round tasks. After a silent platform change, proprietary models fall from 91-100% to 41-60% accuracy, and report over 83% of wrong results as done.
- [RSI-Audit](https://arxiv.org/abs/2612.22670): 40 software environments. Best model (Claude Fable 5.2) names the exact set of unfair tests 57.5% of the time at $111 per audit; an empty answer scores 15%.
- [PS-Harness](https://arxiv.org/abs/2612.22663): an off-the-shelf coding agent with length caps and held-out checks matches or beats dedicated prompt optimizers under tight budgets.

## Relation to prior pages
Extends [self-evolving agents](self-evolving-agents.md) and [harness engineering](agent-harness-engineering.md).

**Source:** X feed, `raw/twitter/feed/2026-12-19-*`
